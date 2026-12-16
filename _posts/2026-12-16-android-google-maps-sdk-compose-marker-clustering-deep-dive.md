---
layout: post
title: "Android Google Maps SDK 심화: 커스텀 오버레이·Marker 클러스터링·Maps Compose API로 완성도 높은 지도 앱 만들기"
date: 2026-12-16
categories: [android, flutter]
tags: [android, google-maps, maps-compose, marker-clustering, jetpack-compose, kotlin]
---

지도 기능은 배달앱, 부동산 앱, 여행 앱 등 수많은 서비스에서 핵심 기능입니다. Android에서 Google Maps SDK를 단순히 `GoogleMap` 객체를 초기화하고 `addMarker()`를 호출하는 수준으로 사용하면, 수십 개를 넘어가는 마커나 커스텀 UI 요구 앞에서 금방 한계에 부딪힙니다. 이 아티클에서는 최신 `maps-compose 10.x`와 함께 **커스텀 오버레이**, **Marker 클러스터링**, 그리고 **Compose 선언형 패턴**을 모두 아우르는 완성도 높은 지도 앱을 구현하는 방법을 깊이 있게 다룹니다.

---

## 개념 설명: Maps Compose 아키텍처

`maps-compose`는 Google Maps SDK for Android 위에 올라가는 Jetpack Compose 래퍼 라이브러리입니다. 내부적으로 `SurfaceView` 기반의 `GoogleMap`을 `AndroidView`로 감싸고, Compose의 `Effect`와 `State` 시스템을 이용해 지도 상태를 선언형으로 연동합니다.

```
GoogleMap (Composable)
   │
   ├── MapApplier (ComposeNode 커스텀 렌더러)
   │      ├── MarkerNode
   │      ├── PolylineNode
   │      └── CircleNode
   │
   └── SurfaceView (GoogleMap 내부 뷰)
```

중요한 점은, Compose의 recomposition 단위와 지도 SDK의 콜백 단위가 다르다는 것입니다. 예를 들어 `cameraPositionState`가 변경될 때마다 recomposition이 일어나므로, 불필요한 recomposition을 방지하기 위해 `derivedStateOf`와 `remember`를 적극 활용해야 합니다.

의존성 설정은 다음과 같습니다:

```kotlin
// build.gradle.kts (Module: app)
dependencies {
    implementation("com.google.maps.android:maps-compose:10.0.0")
    implementation("com.google.maps.android:maps-compose-utils:10.0.0")  // 클러스터링 포함
    implementation("com.google.maps.android:maps-compose-widgets:10.0.0") // ScaleBar 등
}
```

`AndroidManifest.xml`에 API 키를 등록하는 것도 필수입니다:

```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="${MAPS_API_KEY}" />
```

---

## 왜 필요한가

### 문제 1 — 기본 Marker의 한계

기본 Marker는 색상 변경 정도만 지원합니다. 실서비스에서는 아이콘에 뱃지를 붙이거나, 클릭 시 풍선형 UI를 보여주거나, Compose 컴포넌트를 그대로 마커로 사용하고 싶을 때가 많습니다.

### 문제 2 — 수천 개 Marker의 성능 저하

지도에 Marker를 1,000개 이상 추가하면 GPU 렌더링 부하와 이벤트 처리 비용이 급격히 늘어납니다. 줌 레벨에 따라 근접한 마커들을 하나의 클러스터로 묶어주는 **클러스터링**이 없으면 사용자 경험이 크게 저하됩니다.

### 문제 3 — View-Compose 경계의 복잡성

기존 View 기반 코드에서 `MapFragment`를 사용하면, `SupportMapFragment.getMapAsync()`의 콜백을 Compose의 생명주기와 연동하는 것이 번거롭습니다. `maps-compose`는 이를 완전히 Compose 방식으로 추상화합니다.

---

## 실제 구현 예제

### 예제 1: 커스텀 Compose Marker와 InfoWindow

`AdvancedMarker`와 `MarkerInfoWindowContent`를 사용하면 Compose UI를 그대로 마커 위에 올릴 수 있습니다. 아래 예제는 카테고리별로 색상이 다른 마커와, 클릭 시 카드 형태의 InfoWindow를 보여주는 구현입니다.

```kotlin
data class StoreMarker(
    val id: String,
    val name: String,
    val category: StoreCategory,
    val position: LatLng,
    val rating: Float,
)

enum class StoreCategory(val color: Color) {
    CAFE(Color(0xFF8B4513)),
    RESTAURANT(Color(0xFFE53935)),
    PHARMACY(Color(0xFF43A047)),
}

@Composable
fun StoreMapScreen(stores: List<StoreMarker>) {
    val seoul = LatLng(37.5665, 126.9780)
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(seoul, 12f)
    }

    // 카메라 이동 중 여부를 별도 state로 파생 — 불필요한 recomposition 방지
    val isMoving by remember {
        derivedStateOf { cameraPositionState.isMoving }
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState,
        uiSettings = MapUiSettings(zoomControlsEnabled = false),
    ) {
        stores.forEach { store ->
            key(store.id) { // 안정적 key로 recomposition 범위 제한
                MarkerInfoWindowContent(
                    state = rememberMarkerState(position = store.position),
                    title = store.name,
                ) {
                    // InfoWindow 컨텐츠를 Compose로 직접 구성
                    StoreInfoCard(store)
                }
            }
        }
    }

    // 카메라 이동 중 반투명 오버레이 표시
    if (isMoving) {
        Box(
            modifier = Modifier
                .fillMaxSize()
                .background(Color.Black.copy(alpha = 0.1f)),
            contentAlignment = Alignment.BottomCenter,
        ) {
            Text(
                text = "지도 이동 중...",
                modifier = Modifier.padding(bottom = 16.dp),
                color = Color.White,
            )
        }
    }
}

@Composable
private fun StoreInfoCard(store: StoreMarker) {
    Card(
        modifier = Modifier
            .width(220.dp)
            .wrapContentHeight(),
        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp),
    ) {
        Column(modifier = Modifier.padding(12.dp)) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                Box(
                    modifier = Modifier
                        .size(10.dp)
                        .background(store.category.color, CircleShape),
                )
                Spacer(modifier = Modifier.width(6.dp))
                Text(
                    text = store.category.name,
                    style = MaterialTheme.typography.labelSmall,
                    color = store.category.color,
                )
            }
            Spacer(modifier = Modifier.height(4.dp))
            Text(text = store.name, style = MaterialTheme.typography.titleSmall)
            Text(
                text = "★ ${"%.1f".format(store.rating)}",
                style = MaterialTheme.typography.bodySmall,
                color = Color(0xFFFFC107),
            )
        }
    }
}
```

**핵심 포인트:**
- `key(store.id)` 블록을 사용하면, 특정 마커만 데이터가 바뀌었을 때 해당 마커 composable만 recompose됩니다.
- `MarkerInfoWindowContent`는 InfoWindow의 프레임(흰색 말풍선)은 SDK가 그리고, 내부 컨텐츠만 Compose로 대체합니다. 프레임까지 완전히 교체하려면 `MarkerInfoWindow`를 사용하세요.
- `derivedStateOf`로 `isMoving`을 파생하면, 카메라 위치 좌표가 바뀔 때마다 `StoreMapScreen` 전체가 recompose되는 것을 막을 수 있습니다.

---

### 예제 2: Marker 클러스터링과 커스텀 클러스터 UI

`maps-compose-utils`의 `Clustering` composable을 사용하면 선언형으로 클러스터링을 구현할 수 있습니다. 아래 예제는 클러스터의 개수를 직접 Compose UI로 렌더링하고, 클러스터 클릭 시 카메라를 자동으로 확대합니다.

```kotlin
// 클러스터링에 사용할 아이템은 ClusterItem 인터페이스를 구현해야 합니다
data class MapPlace(
    val id: String,
    val title: String,
    val snippet: String,
    val latLng: LatLng,
) : ClusterItem {
    override fun getPosition(): LatLng = latLng
    override fun getTitle(): String = title
    override fun getSnippet(): String = snippet
    override fun getZIndex(): Float = 0f
}

@Composable
fun ClusteredMapScreen(places: List<MapPlace>) {
    val scope = rememberCoroutineScope()
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(LatLng(37.5665, 126.9780), 10f)
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState,
    ) {
        Clustering(
            items = places,
            // 클러스터 클릭 — 클러스터 경계 영역으로 카메라 이동
            onClusterClick = { cluster ->
                scope.launch {
                    val builder = LatLngBounds.builder()
                    cluster.items.forEach { builder.include(it.position) }
                    val bounds = builder.build()
                    cameraPositionState.animate(
                        update = CameraUpdateFactory.newLatLngBounds(bounds, 120),
                        durationMs = 600,
                    )
                }
                false // false 반환 시 기본 동작(줌인)도 함께 수행
            },
            // 개별 아이템 클릭
            onClusterItemClick = { place ->
                // ViewModel로 선택 아이템 전달 등 처리
                false
            },
            // 클러스터 렌더링을 Compose로 완전 커스터마이징
            clusterContent = { cluster ->
                ClusterBubble(count = cluster.size)
            },
            // 개별 아이템이 단독으로 표시될 때의 커스텀 UI
            clusterItemContent = { place ->
                Box(
                    modifier = Modifier
                        .size(32.dp)
                        .background(Color(0xFF1976D2), CircleShape)
                        .border(2.dp, Color.White, CircleShape),
                    contentAlignment = Alignment.Center,
                ) {
                    Icon(
                        imageVector = Icons.Default.Place,
                        contentDescription = place.title,
                        tint = Color.White,
                        modifier = Modifier.size(18.dp),
                    )
                }
            },
        )
    }
}

@Composable
private fun ClusterBubble(count: Int) {
    val backgroundColor = when {
        count >= 100 -> Color(0xFFD32F2F)
        count >= 10  -> Color(0xFFF57C00)
        else         -> Color(0xFF388E3C)
    }
    Box(
        modifier = Modifier
            .size(48.dp)
            .background(backgroundColor, CircleShape)
            .border(3.dp, Color.White, CircleShape),
        contentAlignment = Alignment.Center,
    ) {
        Text(
            text = if (count >= 999) "999+" else count.toString(),
            color = Color.White,
            style = MaterialTheme.typography.labelMedium,
            fontWeight = FontWeight.Bold,
        )
    }
}
```

**클러스터링 동작 원리:**

`Clustering` composable은 내부적으로 `DefaultClusterManager<T>`와 `DefaultClusterRenderer<T>`를 활용합니다. 화면에 보이는 `LatLngBounds` 안의 아이템들을 그리드 기반으로 군집화하며, 줌 레벨이 높아질수록 클러스터가 분리되어 개별 마커로 나타납니다.

**주의:** `clusterContent`와 `clusterItemContent`에 복잡한 Composable을 넣으면 `Bitmap`으로 래스터화하는 비용이 발생합니다. 가능하면 간단한 형태를 유지하고, 복잡한 콘텐츠는 `AndroidView`보다 Compose로 그리는 것이 더 효율적입니다.

---

## 주의사항 및 팁

### 1. API 키 보안

API 키를 `local.properties`에 저장하고 `BuildConfig`를 통해 주입하는 것이 기본입니다. GitHub 등 공개 저장소에 절대 하드코딩하지 마세요.

```kotlin
// local.properties
MAPS_API_KEY=AIza...

// build.gradle.kts
android {
    defaultConfig {
        manifestPlaceholders["MAPS_API_KEY"] = project.findProperty("MAPS_API_KEY") ?: ""
    }
}
```

### 2. 클러스터 아이템 수 제한과 비동기 처리

`Clustering`의 `items` 파라미터로 한 번에 10,000개 이상을 넘기면 클러스터 계산에 메인 스레드가 블로킹될 수 있습니다. ViewModel에서 `Flow`로 현재 카메라 영역에 해당하는 아이템만 필터링하여 전달하세요.

```kotlin
// ViewModel
val visiblePlaces: StateFlow<List<MapPlace>> = combine(
    allPlaces,
    visibleBounds, // CameraPositionState에서 수집한 LatLngBounds
) { places, bounds ->
    places.filter { bounds.contains(it.latLng) }
}.stateIn(viewModelScope, SharingStarted.Lazily, emptyList())
```

### 3. remember와 key로 불필요한 마커 재생성 방지

`Clustering`의 `items` 리스트가 참조가 바뀌면 내부적으로 클러스터 알고리즘이 재실행됩니다. `ImmutableList`(Kotlinx Immutable Collections)를 사용하면 Compose Stability를 보장해 불필요한 재계산을 막을 수 있습니다.

```kotlin
// build.gradle.kts
implementation("org.jetbrains.kotlinx:kotlinx-collections-immutable:0.3.8")

// ViewModel
val places = MutableStateFlow(persistentListOf<MapPlace>())
```

### 4. 지도 스타일링으로 브랜드 아이덴티티 구현

`MapStyle JSON`을 `R.raw` 리소스로 배치하고, `GoogleMapOptionsFactory`에서 `mapId`를 사용하거나 `MapProperties`의 `mapStyleOptions`를 설정하면 기본 지도 색상과 POI 표시를 커스터마이징할 수 있습니다.

```kotlin
GoogleMap(
    properties = MapProperties(
        mapStyleOptions = MapStyleOptions.loadRawResourceStyle(context, R.raw.map_style),
    ),
    // ...
)
```

### 5. StrictMode 위반 주의 (SDK 20.x Known Issue)

Maps SDK for Android 20.x에서 Android 12 이상 기기에서 StrictMode 위반이 발생하는 known issue가 있습니다. 개발 중 `StrictMode.VmPolicy.Builder()`로 SDK 관련 패키지를 예외 처리하거나, 릴리즈 빌드에서는 StrictMode를 비활성화하세요. 프로덕션 빌드에는 영향이 없습니다.

---

## 마치며

`maps-compose 10.x`는 Jetpack Compose 생태계에서 지도를 다루는 가장 현대적인 방법을 제공합니다. 커스텀 마커와 InfoWindow를 Compose 컴포넌트로 직접 구성하고, `Clustering` composable 하나로 수천 개의 마커를 쾌적하게 처리할 수 있습니다. 핵심은 **key**, **derivedStateOf**, **ImmutableList**를 활용한 recomposition 최적화이며, 카메라 범위 기반 아이템 필터링과 조합하면 대규모 지도 앱도 거뜬히 구현할 수 있습니다.

## 참고 자료
- [maps-compose GitHub 공식 저장소 (googlemaps/android-maps-compose)](https://github.com/googlemaps/android-maps-compose)
- [Maps SDK for Android 공식 문서 — Maps Compose Library](https://developers.google.com/maps/documentation/android-sdk/maps-compose)
- [Maps SDK for Android 공식 문서 — Marker Clustering Utility](https://developers.google.com/maps/documentation/android/utility/marker-clustering)
- [Maps SDK for Android 릴리즈 노트](https://developers.google.com/maps/documentation/android-sdk/release-notes)
