---
layout: post
title: "Jetpack Compose LazyVerticalStaggeredGrid 심화: 핀터레스트 스타일 가변 높이 그리드 완전 정복"
date: 2026-12-28
categories: [android, flutter]
tags: [android, jetpack-compose, lazygrid, staggeredgrid, kotlin, compose, performance, ui]
---

앱에서 사진 갤러리, 소셜 피드, 쇼핑 목록처럼 각 아이템의 높이가 콘텐츠에 따라 달라지는 UI를 만들어본 적 있으신가요? `LazyVerticalGrid`로 시도하면 셀 높이가 균일하게 고정되어 짧은 카드 아래에 어색한 빈 공간이 생깁니다. 이 문제를 해결하기 위해 Compose Foundation 1.3.0부터 도입된 `LazyVerticalStaggeredGrid`는 각 열이 독립적으로 아이템을 쌓아가는 **엇갈린 그리드(Staggered Grid)** 방식으로 공간을 최대한 활용합니다. 이 글에서는 기본 사용법부터 혼합 콘텐츠 구성, 성능 최적화까지 실전 예제와 함께 완전히 살펴봅니다.

---

## 1. LazyVerticalGrid vs LazyVerticalStaggeredGrid — 무엇이 다른가?

### 균일 그리드의 한계

`LazyVerticalGrid`는 행(row)을 기반으로 레이아웃을 구성합니다. 같은 행의 모든 셀 높이는 그 행에서 가장 큰 아이템 높이에 맞춰 고정됩니다. 아이템 높이가 제각각인 콘텐츠를 다루면 짧은 카드 아래에 반드시 빈 공간이 생기고, 콘텐츠 밀도가 떨어지며 시각적으로 어색한 레이아웃이 됩니다.

```
LazyVerticalGrid 예시 (높이 불균형):
+----------+----------+
| 짧은 카드  | 긴 카드   |
|           |          |
| (빈 공간)  | (계속됨)  |
|           |          |
+----------+----------+
```

### Staggered Grid의 접근 방식

`LazyVerticalStaggeredGrid`는 행 개념 대신 각 열(column)이 독립적으로 아이템을 쌓아갑니다. 새 아이템이 추가될 때 가장 짧은 열에 배치하므로 모든 열의 높이가 비슷하게 유지됩니다. Pinterest, Unsplash 같은 앱이 이 방식을 사용합니다.

| 비교 항목 | `LazyVerticalGrid` | `LazyVerticalStaggeredGrid` |
|-----------|--------------------|-----------------------------|
| 셀 높이 | 행 내 최대 높이로 고정 | 콘텐츠에 따라 개별 결정 |
| 레이아웃 단위 | 행(Row) | 열(Column) 독립 성장 |
| 도입 버전 | Compose 1.0 | Compose 1.3 |
| 아이템 배치 순서 | 행 → 열 순서 | 가장 짧은 열에 삽입 |
| 대표 사용처 | 앱 아이콘 그리드, 균일 갤러리 | 사진 갤러리, 소셜 피드, 쇼핑몰 |

---

## 2. 왜 지금 LazyVerticalStaggeredGrid를 써야 하는가?

### 2-1. 콘텐츠 밀도와 사용자 경험

전형적인 소셜 피드나 사진 앱에서 사용자는 더 많은 콘텐츠를 한 화면에 보고 싶어 합니다. Staggered Grid는 빈 공간 없이 콘텐츠를 촘촘하게 채워 스크롤 없이 더 많은 정보를 제공합니다.

### 2-2. 멀티폼팩터 대응

`StaggeredGridCells.Adaptive(minSize)` 옵션을 사용하면 휴대폰, 태블릿, 폴더블 기기에서 화면 너비에 따라 열 수가 자동으로 조정됩니다. 별도의 분기 처리 없이 반응형 레이아웃이 완성됩니다.

### 2-3. 최신 Compose API와 완전히 통합

Compose 1.7+의 `Modifier.animateItem()`, Compose Foundation 1.9+의 `LazyLayoutCacheWindow` 등 최신 성능 최적화 API가 모두 지원됩니다.

---

## 3. 실제 구현 예제 1: 핀터레스트 스타일 사진 갤러리

가변 높이 카드를 가진 기본적인 Staggered Grid 구현입니다.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.staggeredgrid.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp

data class PhotoItem(
    val id: Int,
    val title: String,
    val heightDp: Int,
    val backgroundColor: Color
)

@Composable
fun PinterestGallery(photos: List<PhotoItem>) {
    // rememberLazyStaggeredGridState()는 rememberSaveable과 통합되어
    // 화면 회전·프로세스 종료 후에도 스크롤 위치가 자동 복원됩니다.
    val state = rememberLazyStaggeredGridState()

    LazyVerticalStaggeredGrid(
        // 최소 너비 160dp를 유지하면서 화면에 맞는 최대 열 수를 자동 결정
        // 폰: 2열, 태블릿: 3~4열로 자동 적응
        columns = StaggeredGridCells.Adaptive(minSize = 160.dp),
        modifier = Modifier.fillMaxSize(),
        state = state,
        contentPadding = PaddingValues(12.dp),
        verticalItemSpacing = 8.dp,
        horizontalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(
            items = photos,
            // key: 아이템 고유 식별자. 없으면 인덱스 기반 추적으로
            // 목록 앞부분 삽입 시 전체 재구성이 발생합니다.
            key = { photo -> photo.id },
            // contentType: 같은 타입끼리 뷰 재사용 힌트 제공
            contentType = { "photo_card" }
        ) { photo ->
            PhotoCard(photo = photo)
        }
    }
}

@Composable
fun PhotoCard(photo: PhotoItem) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .height(photo.heightDp.dp)
            // animateItem(): Compose 1.7+에서 animateItemPlacement()를 대체합니다.
            // 삽입(fadeIn), 삭제(fadeOut), 이동 애니메이션을 한 번에 처리합니다.
            .animateItem(),
        shape = RoundedCornerShape(12.dp),
        elevation = CardDefaults.cardElevation(defaultElevation = 2.dp)
    ) {
        Box(
            modifier = Modifier
                .fillMaxSize()
                .background(photo.backgroundColor)
        ) {
            Text(
                text = photo.title,
                modifier = Modifier.padding(12.dp),
                style = MaterialTheme.typography.labelMedium,
                color = Color.White
            )
        }
    }
}
```

### 핵심 파라미터 정리

**`columns` — 그리드 구조 결정**

- `StaggeredGridCells.Fixed(count)`: 항상 `count`개의 열을 유지합니다. 디자인에서 열 수가 명시된 경우 사용합니다.
- `StaggeredGridCells.Adaptive(minSize)`: 화면 너비 ÷ minSize 만큼의 최대 열 수를 계산합니다. 반응형 UI에 적합합니다.

**`verticalItemSpacing` vs `horizontalArrangement`**

- `verticalItemSpacing`: 같은 열 내 아이템 간 수직 간격
- `horizontalArrangement = Arrangement.spacedBy(dp)`: 열 사이의 수평 간격

---

## 4. 실제 구현 예제 2: 섹션 헤더와 혼합 콘텐츠

`StaggeredGridItemSpan`을 활용하면 특정 아이템이 전체 행 너비를 차지하는 헤더나 광고 배너를 삽입할 수 있습니다.

```kotlin
import androidx.compose.foundation.lazy.staggeredgrid.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.*
import androidx.compose.ui.unit.*
import androidx.compose.foundation.layout.*

// 피드 아이템을 sealed class로 모델링
sealed class FeedItem {
    data class SectionHeader(val title: String, val subtitle: String) : FeedItem()
    data class ContentCard(
        val id: Int,
        val text: String,
        val heightDp: Int
    ) : FeedItem()
    data class BannerAd(val adId: String) : FeedItem()
}

@Composable
fun MixedContentFeed(
    sections: Map<String, List<FeedItem.ContentCard>>,
    onCardClick: (Int) -> Unit
) {
    val state = rememberLazyStaggeredGridState()
    val coroutineScope = rememberCoroutineScope()

    LazyVerticalStaggeredGrid(
        columns = StaggeredGridCells.Fixed(2),
        modifier = Modifier.fillMaxSize(),
        state = state,
        contentPadding = PaddingValues(16.dp),
        verticalItemSpacing = 10.dp,
        horizontalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        sections.forEach { (sectionTitle, cards) ->

            // FullLine: 모든 열을 가로질러 전체 너비 사용
            // 섹션 헤더, 광고, 구분선에 활용
            item(
                span = StaggeredGridItemSpan.FullLine,
                contentType = "section_header"
            ) {
                SectionHeaderItem(title = sectionTitle)
            }

            // SingleLane: 하나의 열에 배치 (기본값)
            items(
                items = cards,
                key = { card -> card.id },
                contentType = { "content_card" },
                span = { StaggeredGridItemSpan.SingleLane }
            ) { card ->
                ContentCardItem(
                    card = card,
                    onClick = { onCardClick(card.id) }
                )
            }

            // 섹션 사이 배너 광고 삽입
            item(
                span = StaggeredGridItemSpan.FullLine,
                contentType = "banner_ad"
            ) {
                BannerAdItem()
            }
        }
    }

    // 맨 위로 스크롤 버튼 (스크롤 위치 감지)
    val showScrollToTop by remember {
        derivedStateOf { state.firstVisibleItemIndex > 5 }
    }

    if (showScrollToTop) {
        FloatingActionButton(
            onClick = {
                coroutineScope.launch {
                    state.animateScrollToItem(index = 0)
                }
            }
        ) {
            Text("↑")
        }
    }
}

@Composable
fun SectionHeaderItem(title: String) {
    Surface(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 8.dp),
        color = MaterialTheme.colorScheme.primaryContainer,
        shape = RoundedCornerShape(8.dp)
    ) {
        Text(
            text = title,
            modifier = Modifier.padding(horizontal = 16.dp, vertical = 12.dp),
            style = MaterialTheme.typography.titleMedium,
            color = MaterialTheme.colorScheme.onPrimaryContainer
        )
    }
}

@Composable
fun ContentCardItem(card: FeedItem.ContentCard, onClick: () -> Unit) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .height(card.heightDp.dp)
            .animateItem(),
        onClick = onClick
    ) {
        Text(
            text = card.text,
            modifier = Modifier.padding(12.dp),
            style = MaterialTheme.typography.bodySmall
        )
    }
}

@Composable
fun BannerAdItem() {
    Surface(
        modifier = Modifier
            .fillMaxWidth()
            .height(60.dp),
        color = MaterialTheme.colorScheme.tertiaryContainer,
        shape = RoundedCornerShape(8.dp)
    ) {
        Box(contentAlignment = Alignment.Center) {
            Text(
                text = "광고 배너",
                style = MaterialTheme.typography.labelLarge,
                color = MaterialTheme.colorScheme.onTertiaryContainer
            )
        }
    }
}
```

### StaggeredGridItemSpan 요약

| 값 | 설명 | 사용 사례 |
|----|------|-----------|
| `SingleLane` | 하나의 열에만 배치 (기본값) | 일반 카드, 이미지 |
| `FullLine` | 모든 열에 걸쳐 전체 너비 사용 | 섹션 헤더, 배너, 구분선 |

---

## 5. 주의사항 및 성능 최적화 팁

### 5-1. key와 contentType은 반드시 설정하세요

`key`가 없으면 Compose는 인덱스로 아이템을 추적합니다. 목록 맨 앞에 새 아이템이 삽입되면 모든 아이템의 인덱스가 바뀌어 전체 재구성(full recomposition)이 발생하고 `animateItem()`도 올바르게 동작하지 않습니다.

```kotlin
// ❌ key 없음 — 삽입 시 전체 재구성, 애니메이션 오작동
items(photos) { photo -> PhotoCard(photo) }

// ✅ key 사용 — ID 기반 추적, 최소 재구성 보장
items(photos, key = { it.id }, contentType = { "photo" }) { photo ->
    PhotoCard(photo)
}
```

`contentType`은 Compose가 같은 타입의 아이템끼리 내부 뷰 풀(composition pool)을 재사용하도록 힌트를 줍니다. 여러 타입(헤더, 카드, 광고)이 혼합된 경우 각각 다른 contentType을 지정해야 올바른 재사용이 이루어집니다.

### 5-2. LazyLayoutCacheWindow로 프리패치 튜닝 (Compose Foundation 1.9+)

기본적으로 그리드는 현재 뷰포트 아래 50%(aheadFraction = 0.5f)를 미리 컴포지션합니다. 사용자가 빠르게 스크롤하는 콘텐츠라면 이 값을 늘릴 수 있습니다.

```kotlin
// aheadFraction = 0.8f: 뷰포트 아래 80%까지 미리 컴포지션
// behindFraction = 0.2f: 뷰포트 위 20%까지 유지
LazyVerticalStaggeredGrid(
    columns = StaggeredGridCells.Adaptive(160.dp),
    cacheWindow = LazyLayoutCacheWindow(
        aheadFraction = 0.8f,
        behindFraction = 0.2f
    )
) { ... }
```

**주의**: aheadFraction을 과도하게 늘리면 메모리 사용량이 급증하고 오히려 프레임 드롭이 발생할 수 있습니다. Android Studio Profiler로 메모리와 프레임 타임을 측정하면서 조정하세요.

### 5-3. 이미지 가변 높이 처리 — 서버 메타데이터 활용

가변 높이 그리드에서 이미지를 사용할 때 가장 흔한 실수는 이미지 로딩 완료 후 높이가 결정되어 레이아웃이 흔들리는 것입니다. 서버 응답에 이미지의 `width`와 `height` 메타데이터를 함께 포함하면 로딩 전에 높이를 결정할 수 있습니다.

```kotlin
data class RemoteImage(
    val id: String,
    val url: String,
    val width: Int,  // 원본 이미지 너비 (서버 제공)
    val height: Int  // 원본 이미지 높이 (서버 제공)
)

@Composable
fun RemoteImageCard(image: RemoteImage) {
    val aspectRatio = image.width.toFloat() / image.height.toFloat()

    AsyncImage(
        model = image.url,
        contentDescription = null,
        // aspectRatio로 높이를 로딩 전에 미리 확정
        // 이미지가 로드되어도 레이아웃 흔들림 없음
        modifier = Modifier
            .fillMaxWidth()
            .aspectRatio(aspectRatio)
            .clip(RoundedCornerShape(8.dp))
    )
}
```

### 5-4. StaggeredGridCells 선택 기준

| 상황 | 권장 설정 |
|------|-----------|
| 디자인 시안에 열 수가 명시 | `StaggeredGridCells.Fixed(2)` |
| 폰·태블릿·폴더블 동시 대응 | `StaggeredGridCells.Adaptive(160.dp)` |
| 화면 너비의 특정 비율로 열 설정 | `StaggeredGridCells.FixedSize(140.dp)` |

`Adaptive`를 사용할 때 minSize가 너무 크면 1열로 떨어지고, 너무 작으면 작은 화면에서도 많은 열이 생겨 아이템이 너무 좁아질 수 있으므로 실제 기기에서 반드시 확인하세요.

### 5-5. 중첩 스크롤 주의

`LazyVerticalStaggeredGrid`를 `Column`이나 `LazyColumn` 안에 넣으면 중첩 스크롤 충돌이 발생합니다. 그리드가 전체 콘텐츠의 일부라면 그리드의 `userScrollEnabled = false`로 설정하고 외부 스크롤 컨테이너에 `nestedScroll` 연결을 명시적으로 구성해야 합니다. 가능하면 그리드가 화면 최상위 스크롤 컨테이너가 되는 구조를 권장합니다.

---

## 6. 마무리

`LazyVerticalStaggeredGrid`는 단순한 갤러리부터 복잡한 소셜 피드까지, 가변 높이 콘텐츠를 다루는 모든 시나리오에 최적화된 컴포넌트입니다. `key`, `contentType`, `animateItem()`, `StaggeredGridItemSpan` 같은 세부 API를 적절히 조합하면 성능을 희생하지 않고 풍부한 UI를 구현할 수 있습니다. 최신 Compose Foundation 1.9에서 추가된 `LazyLayoutCacheWindow`는 특히 스크롤 집약적인 앱에서 체감 성능을 크게 높여주는 도구이므로, 프리패치 전략을 고민하고 있다면 적극 활용해 보세요.

---

## 참고 자료

- [Jetpack Compose Lazy lists and grids 공식 가이드](https://developer.android.com/develop/ui/compose/lists)
- [LazyVerticalStaggeredGrid API 레퍼런스](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/staggeredgrid/LazyVerticalStaggeredGrid.composable)
- [Compose Foundation 릴리즈 노트](https://developer.android.com/jetpack/androidx/releases/compose-foundation)
