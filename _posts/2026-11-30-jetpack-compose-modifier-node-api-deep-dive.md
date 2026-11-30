---
layout: post
title: "Jetpack Compose Modifier.Node API 심화: Modifier.composed의 한계를 넘는 고성능 커스텀 Modifier 구현"
date: 2026-11-30
categories: [android, flutter]
tags: [android, jetpack-compose, modifier, modifier-node, kotlin, compose, ui, performance]
---

Jetpack Compose에서 UI 동작을 커스터마이징하는 가장 강력한 도구는 **Modifier**입니다. 그런데 초기 Compose에서 사용되던 `Modifier.composed {}` 방식은 심각한 성능 문제를 내포하고 있었습니다. Compose 1.3.0부터 도입된 **`Modifier.Node` API**는 이 문제를 근본적으로 해결하며, Compose 내부 코드도 이 API로 전환되었습니다. 이 글에서는 `Modifier.Node`의 내부 동작 원리를 이해하고, 실전 커스텀 Modifier를 구현하는 방법을 깊이 있게 살펴봅니다.

## 왜 Modifier.composed는 더 이상 권장되지 않는가

기존 `Modifier.composed {}` 방식을 살펴보겠습니다. 겉보기에는 편리하지만 내부적으로 여러 성능 병목을 만들어냅니다.

```kotlin
// ❌ 더 이상 권장되지 않는 방식
fun Modifier.pressScale(
    pressedScale: Float = 0.95f,
    onClick: () -> Unit
): Modifier = composed {
    val interactionSource = remember { MutableInteractionSource() }
    val isPressed by interactionSource.collectIsPressedAsState()
    val scale by animateFloatAsState(
        targetValue = if (isPressed) pressedScale else 1f,
        animationSpec = spring(),
        label = "pressScale"
    )

    this
        .graphicsLayer {
            scaleX = scale
            scaleY = scale
        }
        .clickable(
            interactionSource = interactionSource,
            indication = null,
            onClick = onClick
        )
}
```

이 코드가 가진 근본적인 문제점은 다음과 같습니다.

**1. 상태 관리 오버헤드:** `remember`와 스냅샷 상태 객체가 Composition 슬롯 테이블에 불필요한 그룹을 추가하여 메모리 압박을 증가시킵니다.

**2. 스킵 불가능:** `composed` 람다가 `Modifier`를 반환하므로 Compose 컴파일러가 스킵 가능하다고 표시할 수 없습니다. 레이아웃이 리컴포지션될 때마다 강제로 재실행됩니다.

**3. 등가성(equality) 파괴:** 외부 확장 함수 자체가 `@Composable`이 아니므로 컴파일러가 내부 람다를 메모이제이션할 수 없습니다. 결과적으로 매 호출마다 새 람다 인스턴스가 생성되어 `ComposedModifier`의 참조 비교가 항상 `false`를 반환하고, 정적 파라미터를 사용하더라도 Compose가 매 프레임마다 변경됐다고 판단합니다.

**4. 스마트 변경 전파 불가:** 최상위 Composable 파라미터 추적이 없어 이전 입력과의 차이(diff)를 비교한 스마트 변경 전파가 불가능합니다.

## Modifier.Node 아키텍처: 세 가지 구성 요소

`Modifier.Node` API는 세 부분으로 이루어집니다. 이 구조는 Compose 자체가 내부적으로 사용하는 것과 동일합니다.

```
[Modifier Factory] → [ModifierNodeElement] → [Modifier.Node]
  (공개 API)           (불변 데이터 홀더)        (장수명 상태 보유)
```

각 구성 요소의 역할을 명확히 이해하는 것이 중요합니다:

- **`Modifier.Node`:** 실제 로직과 상태를 보유합니다. 리컴포지션을 거쳐도 살아남으며, `LayoutNode`당 단 한 번만 생성됩니다.
- **`ModifierNodeElement`:** 불변(immutable) 클래스로, 매 리컴포지션마다 새 인스턴스가 생성됩니다. `equals`를 통해 노드 업데이트 여부를 결정합니다.
- **Modifier Factory:** `Modifier`의 확장 함수로, 공개 API 역할을 합니다.

### 실전 예제 1: 클릭 카운트를 시각화하는 DrawModifierNode

```kotlin
// ✅ Modifier.Node API를 사용한 올바른 구현

// 1단계: Modifier.Node 구현 — 상태와 로직을 보유
private class TapCountHighlightNode(
    private var colors: List<Color>,
) : DelegatingNode(), DrawModifierNode {

    // 상태는 클래스 프로퍼티로 보유 — 리컴포지션 후에도 유지됨
    private var tapCount = 0

    private val pointerInputNode = delegate(
        SuspendingPointerInputModifierNode {
            detectTapGestures {
                tapCount++
                invalidateDraw() // 드로우만 무효화 (레이아웃은 불필요)
            }
        }
    )

    override fun ContentDrawScope.draw() {
        drawRect(colors[tapCount % colors.size])
        drawContent() // 자식 컴포저블을 그 위에 그림
    }

    fun updateColors(newColors: List<Color>) {
        colors = newColors
        invalidateDraw()
    }
}

// 2단계: ModifierNodeElement — 불변 데이터 클래스
private data class TapCountHighlightElement(
    val colors: List<Color>,
) : ModifierNodeElement<TapCountHighlightNode>() {
    override fun create() = TapCountHighlightNode(colors)

    override fun update(node: TapCountHighlightNode) {
        node.updateColors(colors) // 기존 노드를 재사용하고 업데이트
    }
}

// 3단계: Modifier Factory — 공개 API
fun Modifier.tapCountHighlight(colors: List<Color>): Modifier =
    this then TapCountHighlightElement(colors)

// 사용 예
@Composable
fun TapDemo() {
    val colors = listOf(Color.Red, Color.Green, Color.Blue, Color.Yellow)
    Box(
        modifier = Modifier
            .size(200.dp)
            .tapCountHighlight(colors),
        contentAlignment = Alignment.Center
    ) {
        Text("탭해보세요!", color = Color.White, fontWeight = FontWeight.Bold)
    }
}
```

여기서 핵심 포인트는 `tapCount` 상태가 `Modifier.Node` 인스턴스 내에 직접 보유된다는 점입니다. 리컴포지션이 일어나도 노드 인스턴스는 유지되므로 `remember`가 전혀 필요 없습니다.

### 실전 예제 2: CompositionLocal을 올바르게 읽는 LayoutModifierNode

`Modifier.composed`의 또 다른 함정은 `CompositionLocal` 해석 위치 문제입니다. `Modifier.Node`는 이를 올바르게 처리합니다.

```kotlin
// ✅ CompositionLocalConsumerModifierNode를 활용한 적응형 패딩 구현

private class AdaptivePaddingNode(
    var basePadding: Dp,
) : Modifier.Node(), LayoutModifierNode, CompositionLocalConsumerModifierNode {

    override fun MeasureScope.measure(
        measurable: Measurable,
        constraints: Constraints,
    ): MeasureResult {
        // currentValueOf는 modifier가 "사용되는" 위치의 CompositionLocal을 읽음
        // composed {} 방식은 "생성된" 위치의 값을 읽어 버그 발생 가능
        val density = currentValueOf(LocalDensity)
        val extraPadding = currentValueOf(LocalContentColor).alpha * 8.dp

        val totalPaddingPx = with(density) { (basePadding + extraPadding).roundToPx() }
        val horizontal = totalPaddingPx * 2
        val vertical = totalPaddingPx * 2

        val placeable = measurable.measure(
            constraints.offset(-horizontal, -vertical)
        )

        val width = constraints.constrainWidth(placeable.width + horizontal)
        val height = constraints.constrainHeight(placeable.height + vertical)

        return layout(width, height) {
            placeable.place(totalPaddingPx, totalPaddingPx)
        }
    }
}

private data class AdaptivePaddingElement(
    val basePadding: Dp,
) : ModifierNodeElement<AdaptivePaddingNode>() {
    override fun create() = AdaptivePaddingNode(basePadding)

    override fun update(node: AdaptivePaddingNode) {
        node.basePadding = basePadding
    }

    override fun InspectorInfo.inspectableProperties() {
        name = "adaptivePadding"
        properties["basePadding"] = basePadding
    }
}

fun Modifier.adaptivePadding(basePadding: Dp): Modifier =
    this then AdaptivePaddingElement(basePadding)

// 사용 예 — CompositionLocal이 "사용" 시점에 올바르게 해석됨
@Composable
fun AdaptivePaddingDemo() {
    // modifier를 미리 생성하더라도 올바른 CompositionLocal 값이 사용됨
    val modifier = Modifier.adaptivePadding(8.dp)

    CompositionLocalProvider(LocalContentColor provides Color.Red.copy(alpha = 0.5f)) {
        Box(modifier = modifier.background(Color.LightGray)) {
            Text("내부 패딩이 ContentColor alpha에 적응합니다")
        }
    }
}
```

## Modifier.Node 타입 인터페이스 선택 가이드

`Modifier.Node`는 단독으로 사용되지 않으며, 필요한 기능에 따라 하나 이상의 인터페이스를 구현합니다.

| 인터페이스 | 사용 목적 |
|---|---|
| `LayoutModifierNode` | 측정(measure)과 배치(place) 로직 커스터마이징 |
| `DrawModifierNode` | `Canvas`에 직접 그리기 |
| `PointerInputModifierNode` | 터치/마우스 입력 처리 |
| `SemanticsModifierNode` | 접근성 및 테스팅 시맨틱스 추가 |
| `CompositionLocalConsumerModifierNode` | CompositionLocal 올바르게 읽기 |
| `ObserverModifierNode` | Snapshot 상태 변경 감지 |
| `DelegatingNode` | 여러 Node 구현을 하나로 합성 |
| `LayoutAwareModifierNode` | 측정/배치 완료 콜백 수신 |

`DelegatingNode`를 사용하면 여러 기능을 하나의 커스텀 Modifier로 합성할 수 있어 코드 재사용성이 크게 향상됩니다.

## shouldAutoInvalidate로 성능 최적화하기

복잡한 Modifier에서 모든 프로퍼티 변경마다 전체 레이아웃을 무효화하는 것은 낭비입니다. `shouldAutoInvalidate`를 `false`로 설정하고 필요한 단계만 선택적으로 무효화할 수 있습니다.

```kotlin
class OptimizedNode(
    var color: Color,
    var size: IntSize,
    var onClick: () -> Unit
) : DelegatingNode(), LayoutModifierNode, DrawModifierNode {

    // 자동 무효화 비활성화 — 직접 제어
    override val shouldAutoInvalidate: Boolean get() = false

    fun update(color: Color, size: IntSize, onClick: () -> Unit) {
        if (this.color != color) {
            this.color = color
            invalidateDraw() // color 변경 시 드로우만 무효화
        }
        if (this.size != size) {
            this.size = size
            invalidateMeasurement() // size 변경 시 레이아웃 무효화
        }
        // onClick만 변경 시 아무것도 무효화하지 않음
        this.onClick = onClick
    }
}
```

## 주의사항과 실전 팁

**1. `ModifierNodeElement`는 반드시 `equals`와 `hashCode`를 올바르게 구현하세요.**
`data class`를 사용하면 자동으로 처리됩니다. 잘못 구현하면 불필요한 `update` 호출이 발생합니다.

**2. `update` 메서드에서 새 노드를 생성하지 마세요.**
`update`의 목적은 기존 노드를 재사용하면서 프로퍼티를 갱신하는 것입니다. 새 인스턴스를 만들면 `Modifier.Node`의 성능 이점이 사라집니다.

**3. 생명주기 콜백을 활용하세요.**
- `onAttach()`: 노드가 레이아웃 트리에 추가될 때 (LaunchedEffect 대체)
- `onDetach()`: 노드가 제거될 때 (DisposableEffect의 onDispose 대체)
- `coroutineScope`: 노드 생명주기에 연결된 코루틴 스코프

**4. `drawContent()`를 잊지 마세요.**
`DrawModifierNode`에서 자식 컴포저블을 그려야 한다면 반드시 `drawContent()`를 호출해야 합니다. 빠뜨리면 자식이 화면에 보이지 않습니다.

**5. 단순한 경우엔 굳이 `Modifier.Node`를 쓸 필요가 없습니다.**
기존 Modifier를 체이닝하거나 `@Composable` Modifier Factory로 충분한 경우가 많습니다. `Modifier.Node`는 상태를 보유하거나 여러 단계(드로우+레이아웃+입력)가 혼합될 때 진가를 발휘합니다.

## 정리

`Modifier.Node` API는 단순히 `Modifier.composed`의 대체재가 아닙니다. 커스텀 Modifier 개발의 패러다임 전환입니다. 노드 인스턴스의 장수명(long-lived) 특성 덕분에 `remember`, `LaunchedEffect`, `DisposableEffect` 없이도 상태를 올바르게 관리할 수 있고, 세밀한 무효화 제어로 불필요한 리컴포지션을 완전히 차단할 수 있습니다. Compose UI 1.3.0 이상을 사용하는 프로젝트라면 새로운 커스텀 Modifier는 반드시 이 API를 기반으로 작성하세요.

## 참고 자료

- [Create custom modifiers — Android Developers](https://developer.android.com/develop/ui/compose/custom-modifiers)
- [Migrate from Modifier.composed to Modifier.Node — Android Developers](https://developer.android.com/develop/ui/compose/custom-modifiers-node)
