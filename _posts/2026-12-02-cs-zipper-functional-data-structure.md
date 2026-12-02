---
layout: post
title: "지퍼(Zipper) 자료구조 완전 정복: 불변 자료구조를 효율적으로 탐색·수정하는 함수형 패턴"
date: 2026-12-02
categories: [cs, computer-science]
tags: [zipper, functional-programming, immutable-data-structure, haskell, tree, one-hole-context]
---

## 개념 설명

지퍼(Zipper)는 1997년 Gérard Huet이 발표한 함수형 프로그래밍 기법으로, 불변(immutable) 자료구조 내의 특정 위치를 효율적으로 탐색하고 수정할 수 있게 해줍니다. Clojure의 `clojure.zip` 라이브러리, Xmonad 창 관리자, Elm의 UI 트리 조작 등 다양한 현실 시스템에서 사용됩니다.

함수형 언어에서는 모든 자료구조가 불변이기 때문에 트리의 한 노드를 수정하려면 그 경로의 모든 조상 노드를 새로 복사해야 합니다. 지퍼는 **현재 포커스 위치**와 **그 위치로 돌아오는 데 필요한 문맥(context)**을 함께 유지하여, 마치 가변 자료구조처럼 O(1)에 이동하고 수정할 수 있는 인터페이스를 제공합니다.

### 핵심 개념: 원-홀 문맥(One-Hole Context)

지퍼의 핵심 아이디어는 "구멍이 하나 있는 자료구조(One-Hole Context)"입니다. 현재 포커스가 위치한 노드를 제거한 나머지 구조가 문맥이 되고, 이 문맥과 현재 노드를 쌍으로 유지합니다.

예를 들어 이진 트리 `Tree a = Leaf | Node (Tree a) a (Tree a)`에서 지퍼는 다음과 같이 정의됩니다:

```
Zipper a = (Tree a, [Crumb a])  -- (현재 포커스, 경로 역추적 정보)
Crumb a  = LeftCrumb  a (Tree a)  -- 왼쪽으로 이동했을 때 (부모값, 오른쪽 형제)
         | RightCrumb a (Tree a)  -- 오른쪽으로 이동했을 때 (부모값, 왼쪽 형제)
```

경로 추적 정보(breadcrumbs)는 올라갈 때 원래 트리를 재구성하는 데 쓰입니다. 옷의 지퍼를 열고(하강) 닫는(상승) 동작과 유사해서 "Zipper"라는 이름이 붙었습니다.

---

## 왜 필요한가

순수 함수형 언어에서 트리 편집기나 텍스트 편집기를 구현한다고 가정해봅시다. 사용자가 커서를 움직이며 내용을 수정하는 작업을 반복할 때, 지퍼 없이 구현하면 매번 커서 위치까지의 경로 전체를 복사해야 합니다. 깊이가 d인 트리에서 O(d)의 복사가 필요합니다.

지퍼를 사용하면:
- **이동(navigate)**: O(1) — 단순히 (focus, context) 쌍을 교체
- **수정(update)**: O(1) — 현재 포커스 노드만 교체
- **전체 트리 재구성**: O(d) — 경로를 따라 위로 올라가며 재구성

### 실제 적용 사례

| 시스템 | 활용 방식 |
|--------|-----------|
| **Xmonad** | 창 포커스 관리. 현재 포커스된 창을 지퍼로 추적하여 O(1) 창 전환 |
| **Clojure clojure.zip** | XML/JSON 트리 탐색·수정 라이브러리 |
| **Coq/Agda** | 증명 보조기에서 증명 트리 탐색 |
| **텍스트 편집기** | Rope 자료구조와 결합하여 커서 위치 추적 |

---

## 실제 구현 예제

### 예제 1: Haskell로 이진 트리 지퍼 구현

```haskell
-- 이진 트리 타입 정의
data Tree a = Leaf | Node (Tree a) a (Tree a) deriving (Show)

-- 빵 부스러기: 어느 방향에서 왔는지와 형제 서브트리
data Crumb a
  = LeftCrumb  a (Tree a)  -- 왼쪽 자식으로 이동할 때 (부모값, 오른쪽 형제)
  | RightCrumb a (Tree a)  -- 오른쪽 자식으로 이동할 때 (부모값, 왼쪽 형제)
  deriving (Show)

type Zipper a = (Tree a, [Crumb a])

-- 지퍼 생성: 루트에서 시작
toZipper :: Tree a -> Zipper a
toZipper t = (t, [])

-- 왼쪽 자식으로 이동
goLeft :: Zipper a -> Maybe (Zipper a)
goLeft (Node left x right, cs) = Just (left, LeftCrumb x right : cs)
goLeft _                        = Nothing

-- 오른쪽 자식으로 이동
goRight :: Zipper a -> Maybe (Zipper a)
goRight (Node left x right, cs) = Just (right, RightCrumb x left : cs)
goRight _                        = Nothing

-- 부모로 이동 (지퍼를 올림)
goUp :: Zipper a -> Maybe (Zipper a)
goUp (t, LeftCrumb  x right : cs) = Just (Node t x right, cs)
goUp (t, RightCrumb x left  : cs) = Just (Node left x t, cs)
goUp (_, [])                       = Nothing

-- 현재 포커스 노드 수정
modify :: (a -> a) -> Zipper a -> Zipper a
modify f (Node left x right, cs) = (Node left (f x) right, cs)
modify _ z                        = z

-- 루트까지 올라가서 완성된 트리 반환
toTree :: Zipper a -> Tree a
toTree (t, []) = t
toTree z       = case goUp z of
  Just z' -> toTree z'
  Nothing -> fst z

-- 사용 예시
exampleTree :: Tree Int
exampleTree = Node (Node Leaf 1 Leaf) 2 (Node Leaf 3 Leaf)

-- 오른쪽 자식의 값을 10배로 변경
example :: Tree Int
example =
  let z0 = toZipper exampleTree        -- focus: 전체 트리
      z1 = goRight z0                  -- focus: 오른쪽 자식 (3)
      z2 = fmap (modify (* 10)) z1     -- focus: 30
  in maybe exampleTree toTree z2
-- 결과: Node (Node Leaf 1 Leaf) 2 (Node Leaf 30 Leaf)
```

### 예제 2: Kotlin으로 목록(List) 지퍼 구현

목록 지퍼는 현재 커서 위치를 기준으로 왼쪽 목록과 오른쪽 목록을 역방향으로 유지합니다.

```kotlin
// 목록 지퍼: (왼쪽 역방향, 현재 포커스, 오른쪽)
data class ListZipper<T>(
    val left:  List<T>,
    val focus: T,
    val right: List<T>
) {
    // 오른쪽으로 이동
    fun moveRight(): ListZipper<T>? =
        right.firstOrNull()?.let { next ->
            ListZipper(listOf(focus) + left, next, right.drop(1))
        }

    // 왼쪽으로 이동
    fun moveLeft(): ListZipper<T>? =
        left.firstOrNull()?.let { prev ->
            ListZipper(left.drop(1), prev, listOf(focus) + right)
        }

    // 현재 포커스 수정
    fun modify(f: (T) -> T): ListZipper<T> = copy(focus = f(focus))

    // 현재 위치 앞에 삽입
    fun insert(value: T): ListZipper<T> =
        ListZipper(left, value, listOf(focus) + right)

    // 현재 포커스 삭제 (오른쪽 → 왼쪽 순으로 대체)
    fun delete(): ListZipper<T>? = when {
        right.isNotEmpty() -> ListZipper(left, right.first(), right.drop(1))
        left.isNotEmpty()  -> ListZipper(left.drop(1), left.first(), emptyList())
        else               -> null
    }

    // 전체 목록으로 복원
    fun toList(): List<T> = left.reversed() + listOf(focus) + right

    override fun toString() = "${left.reversed()} [$focus] $right"
}

fun main() {
    val z0 = ListZipper(emptyList(), 1, listOf(2, 3, 4, 5))
    println(z0)                        // [] [1] [2, 3, 4, 5]

    val z1 = z0.moveRight()!!
    println(z1)                        // [1] [2] [3, 4, 5]

    val z2 = z1.modify { it * 100 }
    println(z2)                        // [1] [200] [3, 4, 5]

    val z3 = z2.moveRight()!!.moveRight()!!
    println(z3.toList())               // [1, 200, 3, 4, 5]
}
```

---

## 타입 미분과 지퍼의 관계

Conor McBride는 2001년 놀라운 사실을 발견했습니다: **대수적 데이터 타입(ADT)의 미분(derivative)이 바로 그 타입의 지퍼(원-홀 문맥)와 동일하다**는 것입니다.

이진 트리 `T(a) = 1 + a × T(a)²`를 `a`에 대해 미분하면:

```
∂T/∂a = T(a)² + 2a × T(a) × (∂T/∂a)
```

이는 정확히 `LeftCrumb`/`RightCrumb` 타입의 재귀 구조와 대응됩니다. 이 발견 덕분에 지퍼를 기계적으로 도출할 수 있게 되었고, Haskell의 `lens` 라이브러리와 `generics-sop` 는 이 아이디어를 실용적으로 구현합니다.

---

## 주의사항과 팁

**1. 지퍼는 상태를 명시적으로 관리합니다**

지퍼 자체가 "현재 커서 위치"라는 상태를 담고 있습니다. 함수형 패러다임에서 `State` 모나드로 감싸면 체이닝이 더 자연스러워집니다.

```haskell
import Control.Monad.State

type TreeEdit a r = State (Zipper a) r

moveAndModify :: (a -> a) -> TreeEdit a ()
moveAndModify f = do
  z <- get
  case goRight z of
    Just z' -> put (modify f z')
    Nothing -> return ()
```

**2. 지퍼는 트리 구조에 최적입니다**

DAG(방향 비순환 그래프)나 그래프 구조에서는 단순한 지퍼가 작동하지 않습니다. 공유 포인터가 있는 경우 별도의 처리가 필요합니다.

**3. 타입 안전한 지퍼 vs 범용 지퍼**

`Data.Generics` 라이브러리는 임의의 대수적 타입에 범용 지퍼를 제공하지만 타입 안전성이 약해질 수 있습니다. `lens` 라이브러리의 `Traversal`/`Prism`이 보다 현대적인 접근법입니다.

**4. 성능 고려사항**

함수형 지퍼는 경로(빵 부스러기) 목록을 힙에 유지합니다. 매우 깊은 트리에서는 경로 목록의 메모리 오버헤드가 커질 수 있으므로, 깊이가 수천 이상인 경우 Continuation이나 명령형 구현을 고려하세요.

**5. Clojure에서의 실용적 활용**

```clojure
(require '[clojure.zip :as zip])

;; 중첩 벡터를 지퍼로 탐색하여 짝수를 2배로 변환
(defn double-evens [tree]
  (loop [z (zip/vector-zip tree)]
    (if (zip/end? z)
      (zip/root z)
      (recur (zip/next
               (if (and (number? (zip/node z)) (even? (zip/node z)))
                 (zip/edit z #(* 2 %))
                 z))))))

(double-evens [1 [2 3] [4 [5 6]]])
;; => [1 [4 3] [8 [5 12]]]
```

---

## 참고 자료

- [Huet, G. (1997). The Zipper — Journal of Functional Programming (Tufts 미러)](https://www.cs.tufts.edu/~nr/cs257/archive/gerard-huet/zipper.pdf)
- [Wikipedia: Zipper (data structure)](https://en.wikipedia.org/wiki/Zipper_(data_structure))
- [Haskell Wiki: Zipper](https://wiki.haskell.org/Zipper)
- [McBride, C. (2001). Derivative of a Regular Type — Cambridge University Press](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/CD429AE301A49C755941BD867E133766/S0956796801004129a.pdf/weaving-a-web.pdf)
