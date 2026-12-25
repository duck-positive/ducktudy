---
layout: post
title: "컴파일 타임 함수 실행(CTFE) 완전 정복: C++ constexpr, Rust const fn, Zig comptime으로 런타임 비용 없애기"
date: 2026-12-25
categories: [cs, computer-science]
tags: [ctfe, constexpr, const-fn, comptime, compile-time, rust, cpp, zig, metaprogramming, optimization]
---

프로그래머들은 오랫동안 "계산을 컴파일 시간에 미리 해두면 런타임에 하지 않아도 된다"는 아이디어를 갖고 있었다. 초기 C에서는 `#define` 매크로와 상수 표현식으로 이를 흉내냈지만, 현대 언어들은 **컴파일 타임 함수 실행(Compile-Time Function Evaluation, CTFE)**이라는 강력한 메커니즘을 직접 제공한다.

CTFE를 이해하면 런타임 성능을 그대로 유지하면서 코드의 표현력을 크게 높일 수 있다. 더 나아가 타입 시스템과 결합하면 런타임에서는 불가능한 수준의 정확성 보장도 얻을 수 있다.

---

## CTFE란 무엇인가?

CTFE는 함수를 **컴파일러가 직접 실행**해 그 결과를 프로그램에 내장하는 기술이다.

```
일반 함수:
  소스 코드 → 컴파일 → 기계어 → 런타임에 실행

CTFE 함수:
  소스 코드 → 컴파일러가 직접 실행 → 결과 값 → 기계어에 상수로 내장
                   ↑
           컴파일 단계에서 발생
```

### 상수 폴딩(Constant Folding)과의 차이

**상수 폴딩**은 `2 + 3 * 4`를 컴파일 타임에 `14`로 계산하는 것이다. 이는 모든 컴파일러가 기본으로 수행한다.

**CTFE**는 임의의 복잡한 함수를 컴파일 타임에 실행할 수 있다. 반복문, 조건문, 재귀, 심지어 힙 할당까지 포함하는 함수를 컴파일 타임에 실행한다.

---

## 왜 CTFE가 필요한가?

### 1. 런타임 비용 제로화

sin, cos 테이블, 소수 테이블, 해시 맵 같은 정적 데이터를 소스 코드에서 계산 공식으로 작성하고 컴파일 타임에 테이블로 변환할 수 있다. 런타임 초기화 비용이 사라진다.

### 2. 컴파일 타임 검증

배열 인덱스 범위, 포트 번호 범위, 정규식 유효성 같은 조건을 컴파일 타임에 검사해 런타임 오류를 방지한다.

### 3. 메타프로그래밍 단순화

C++의 복잡한 TMP(Template Metaprogramming)를 CTFE로 대체하면 훨씬 읽기 쉬운 코드로 같은 목표를 달성할 수 있다.

---

## C++: `constexpr`

C++11에서 도입된 `constexpr`은 함수를 컴파일 타임 컨텍스트에서도 실행 가능하게 표시한다.

### 기본 사용법

```cpp
#include <array>
#include <iostream>

// constexpr 함수: 컴파일 타임 또는 런타임에 모두 실행 가능
constexpr long long factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}

// consteval (C++20): 반드시 컴파일 타임에만 실행
consteval int must_be_constexpr(int n) {
    return n * 2;
}

// constexpr 변수: 컴파일 타임 상수
constexpr long long fact_10 = factorial(10);  // 컴파일 타임에 계산
constexpr long long fact_20 = factorial(20);  // 컴파일 타임에 계산

int main() {
    // 어셈블리를 보면 fact_10, fact_20이 직접 상수로 들어가 있음
    std::cout << fact_10 << "\n";  // 3628800
    std::cout << fact_20 << "\n";  // 2432902008176640000
    
    // 런타임 값으로도 호출 가능
    int n;
    std::cin >> n;
    std::cout << factorial(n) << "\n";  // 런타임 실행
    
    return 0;
}
```

### 컴파일 타임 룩업 테이블

CTFE의 강력한 용도는 복잡한 계산을 컴파일 타임에 처리해 정적 테이블로 변환하는 것이다.

```cpp
#include <array>
#include <cmath>
#include <iostream>

// 컴파일 타임 소수 판별
constexpr bool is_prime(int n) {
    if (n < 2) return false;
    if (n == 2) return true;
    if (n % 2 == 0) return false;
    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) return false;
    }
    return true;
}

// 컴파일 타임 소수 테이블 생성 (1~100)
constexpr auto generate_prime_table() {
    std::array<bool, 101> table{};
    for (int i = 0; i <= 100; ++i) {
        table[i] = is_prime(i);
    }
    return table;
}

// 컴파일 타임에 테이블 생성 완료
constexpr auto PRIME_TABLE = generate_prime_table();

// 컴파일 타임 CRC32 테이블
constexpr uint32_t crc32_poly = 0xEDB88320;

constexpr auto generate_crc32_table() {
    std::array<uint32_t, 256> table{};
    for (uint32_t i = 0; i < 256; ++i) {
        uint32_t crc = i;
        for (int j = 0; j < 8; ++j) {
            if (crc & 1)
                crc = (crc >> 1) ^ crc32_poly;
            else
                crc >>= 1;
        }
        table[i] = crc;
    }
    return table;
}

constexpr auto CRC32_TABLE = generate_crc32_table();

uint32_t crc32(const uint8_t* data, size_t len) {
    uint32_t crc = 0xFFFFFFFF;
    for (size_t i = 0; i < len; ++i) {
        crc = CRC32_TABLE[(crc ^ data[i]) & 0xFF] ^ (crc >> 8);
    }
    return crc ^ 0xFFFFFFFF;
}

int main() {
    // PRIME_TABLE과 CRC32_TABLE은 바이너리에 이미 내장됨 (런타임 초기화 비용 0)
    std::cout << "Is 97 prime? " << PRIME_TABLE[97] << "\n";  // 1 (true)
    std::cout << "Is 100 prime? " << PRIME_TABLE[100] << "\n"; // 0 (false)
    
    const uint8_t data[] = "Hello, World!";
    std::cout << "CRC32: " << std::hex << crc32(data, 13) << "\n";
}
```

### C++20 `constexpr` 확장

C++20부터는 `constexpr` 함수 내에서 더 많은 기능을 사용할 수 있다:

```cpp
#include <vector>
#include <string>
#include <algorithm>

// C++20: constexpr에서 vector, string 사용 가능
constexpr std::vector<int> create_sorted_data() {
    std::vector<int> v = {5, 3, 1, 4, 2};
    std::sort(v.begin(), v.end());
    return v;
}

// constexpr에서 try-catch 사용 가능 (C++20)
constexpr int safe_divide(int a, int b) {
    if (b == 0) throw std::invalid_argument("division by zero");
    return a / b;
}
```

---

## Rust: `const fn`

Rust는 `const fn`으로 CTFE를 지원한다. C++보다 제약이 많지만, 그 덕분에 더 강력한 안전성 보장을 제공한다.

### 기본 사용법

```rust
// const fn: 컴파일 타임 또는 런타임에 실행 가능
const fn factorial(n: u64) -> u64 {
    match n {
        0 | 1 => 1,
        n => n * factorial(n - 1),
    }
}

// 컴파일 타임에 계산된 상수
const FACT_10: u64 = factorial(10);
const FACT_15: u64 = factorial(15);

// const generics와 결합: 컴파일 타임 배열 크기
const fn array_sum<const N: usize>(arr: &[i32; N]) -> i32 {
    let mut sum = 0;
    let mut i = 0;
    while i < N {   // const fn에서는 for-in 루프 사용 불가 (Iterator 미지원)
        sum += arr[i];
        i += 1;
    }
    sum
}

const DATA: [i32; 5] = [1, 2, 3, 4, 5];
const DATA_SUM: i32 = array_sum(&DATA);  // 컴파일 타임에 15 계산

fn main() {
    println!("10! = {}", FACT_10);     // 3628800
    println!("15! = {}", FACT_15);     // 1307674368000
    println!("Sum = {}", DATA_SUM);    // 15
    
    // 런타임에도 호출 가능
    let n: u64 = std::env::args()
        .nth(1)
        .and_then(|s| s.parse().ok())
        .unwrap_or(5);
    println!("{}! = {}", n, factorial(n));
}
```

### `const fn`으로 컴파일 타임 검증

CTFE의 가장 강력한 활용은 불변조건(invariant)을 컴파일 타임에 검증하는 것이다.

```rust
// 1~65535 범위의 포트 번호만 허용하는 타입
#[derive(Debug, Clone, Copy)]
struct Port(u16);

impl Port {
    // const fn을 통해 컴파일 타임 검증 가능
    pub const fn new(port: u16) -> Self {
        assert!(port > 0, "Port must be greater than 0");
        Port(port)
    }
    
    pub fn value(self) -> u16 { self.0 }
}

// 컴파일 타임에 유효성 검사
const HTTP_PORT: Port = Port::new(80);
const HTTPS_PORT: Port = Port::new(443);
// const INVALID: Port = Port::new(0);  // 컴파일 오류!

// 고정 크기 해시 맵 (컴파일 타임 초기화)
const fn make_lookup_table() -> [u8; 256] {
    let mut table = [0u8; 256];
    // ASCII 대문자를 소문자로 변환하는 테이블
    let mut i = 0u8;
    loop {
        table[i as usize] = if i >= b'A' && i <= b'Z' {
            i + 32  // 대문자 → 소문자
        } else {
            i
        };
        if i == 255 { break; }
        i += 1;
    }
    table
}

static LOWER_TABLE: [u8; 256] = make_lookup_table();

fn to_lowercase_fast(s: &str) -> Vec<u8> {
    s.bytes().map(|b| LOWER_TABLE[b as usize]).collect()
}

fn main() {
    println!("HTTP port: {}", HTTP_PORT.value());
    let result = to_lowercase_fast("Hello, World!");
    println!("{}", String::from_utf8(result).unwrap());  // "hello, world!"
}
```

### Rust `const fn`의 현재 제약사항

```rust
const fn limited_example() -> i32 {
    // ✅ 가능
    let x = 1 + 2;
    let arr = [0i32; 10];
    
    // ❌ 불가 (안정 버전 기준)
    // let v: Vec<i32> = Vec::new();  // 힙 할당 (nightly에서 가능)
    // let s = String::from("hi");    // 힙 할당
    // println!("{}", x);             // I/O 불가
    // let _ = x as f64;              // 일부 타입 캐스팅 제한
    
    x
}
```

Rust의 const 평가는 의도적으로 보수적이다. 결정론적이고 부작용 없는 연산만 허용해 컴파일 타임 계산의 안전성을 보장한다.

---

## Zig: `comptime`

Zig의 `comptime`은 세 언어 중 가장 강력하고 범용적인 CTFE 메커니즘이다. 함수뿐 아니라 타입 자체를 컴파일 타임에 계산할 수 있다.

### 기본 `comptime` 사용

```zig
const std = @import("std");

// comptime 파라미터를 받는 함수
fn Vector(comptime T: type, comptime N: usize) type {
    return struct {
        data: [N]T,
        
        pub fn add(self: @This(), other: @This()) @This() {
            var result: @This() = undefined;
            comptime var i = 0;
            inline while (i < N) : (i += 1) {
                result.data[i] = self.data[i] + other.data[i];
            }
            return result;
        }
        
        pub fn dot(self: @This(), other: @This()) T {
            var sum: T = 0;
            comptime var i = 0;
            inline while (i < N) : (i += 1) {
                sum += self.data[i] * other.data[i];
            }
            return sum;
        }
    };
}

// 컴파일 타임에 타입 생성
const Vec3f = Vector(f32, 3);
const Vec4i = Vector(i32, 4);

// 컴파일 타임 소수 테이블
fn isPrime(comptime n: usize) bool {
    if (n < 2) return false;
    if (n == 2) return true;
    if (n % 2 == 0) return false;
    var i: usize = 3;
    while (i * i <= n) : (i += 2) {
        if (n % i == 0) return false;
    }
    return true;
}

// 100 이하 소수 테이블 컴파일 타임 생성
const prime_table = blk: {
    var table: [101]bool = undefined;
    @memset(&table, false);
    var i: usize = 0;
    while (i <= 100) : (i += 1) {
        table[i] = isPrime(i);
    }
    break :blk table;
};

pub fn main() !void {
    const v1 = Vec3f{ .data = .{ 1.0, 2.0, 3.0 } };
    const v2 = Vec3f{ .data = .{ 4.0, 5.0, 6.0 } };
    
    const sum = v1.add(v2);
    std.debug.print("Sum: {any}\n", .{sum.data});  // {5.0, 7.0, 9.0}
    
    const dot = v1.dot(v2);
    std.debug.print("Dot: {d}\n", .{dot});  // 32.0
    
    std.debug.print("Is 97 prime? {}\n", .{prime_table[97]});  // true
}
```

### Zig의 `comptime` 타입 제네릭

Zig에서 타입(type)은 `comptime` 컨텍스트에서만 존재하는 일급 값(first-class value)이다. 이를 통해 C++ 템플릿보다 훨씬 명확한 제네릭 코드를 작성할 수 있다.

```zig
const std = @import("std");

// 컴파일 타임에 타입을 받아 타입을 반환하는 함수
fn Stack(comptime T: type) type {
    return struct {
        items: std.ArrayList(T),
        
        pub fn init(allocator: std.mem.Allocator) @This() {
            return .{ .items = std.ArrayList(T).init(allocator) };
        }
        
        pub fn push(self: *@This(), item: T) !void {
            try self.items.append(item);
        }
        
        pub fn pop(self: *@This()) ?T {
            return self.items.popOrNull();
        }
        
        pub fn peek(self: *const @This()) ?T {
            if (self.items.items.len == 0) return null;
            return self.items.items[self.items.items.len - 1];
        }
    };
}

// 타입 체크도 컴파일 타임에
fn maxOf(comptime T: type, a: T, b: T) T {
    // 컴파일 타임 타입 검사
    if (T != i32 and T != f32 and T != f64) {
        @compileError("maxOf only supports i32, f32, f64");
    }
    return if (a > b) a else b;
}
```

---

## 세 언어 비교

| 특성 | C++ `constexpr` | Rust `const fn` | Zig `comptime` |
|------|-----------------|-----------------|----------------|
| 도입 버전 | C++11 | Rust 1.0+ | 처음부터 |
| 힙 할당 | C++20부터 가능 | nightly만 | 불가 |
| 타입을 값으로 | 불가 | 불가 | 가능 |
| I/O | 불가 | 불가 | 불가 |
| 반복 한계 | 없음 (기본값 있음) | 없음 | 없음 |
| 오류 메시지 | 복잡함 | 명확함 | 매우 명확함 |
| 제네릭 | 템플릿 | const generics | comptime 파라미터 |

---

## 컴파일러 내부: CTFE는 어떻게 동작하는가?

CTFE는 컴파일러 내부의 **인터프리터**로 구현된다.

1. **파싱**: 소스 코드를 AST로 변환
2. **const 컨텍스트 감지**: `constexpr`/`const fn`/`comptime` 호출 위치 식별
3. **인터프리터 실행**: 컴파일러 내장 인터프리터가 AST를 직접 실행
4. **결과 내장**: 계산된 값이 컴파일된 바이너리에 상수로 삽입

```
Rust 컴파일러 (rustc)의 CTFE 파이프라인:

소스 → HIR → MIR → MIRI (MIR Interpreter) → 상수 값
                     ↑
              const fn 평가 엔진
              (Miri: MIR Interpreter Research Implementation)
```

Zig의 경우 ZIR(Zig Intermediate Representation)을 직접 인터프리팅하는 방식으로 구현된다.

---

## 주의사항과 팁

### 컴파일 시간 증가

복잡한 CTFE는 컴파일 시간을 증가시킨다. 특히 100만 개 원소 테이블을 컴파일 타임에 생성하면 컴파일이 느려질 수 있다. 적절한 사전 계산과 하드코딩 사이의 균형을 찾아야 한다.

### 무한 재귀 감지

컴파일러는 CTFE 무한 재귀를 감지하고 오류를 보고한다. C++은 기본 1,024 단계, Rust는 128 단계로 제한된다 (변경 가능).

```cpp
// C++: 재귀 한계 조정
#pragma GCC optimize("constexpr-depth=10000")
// 또는 iterative로 재작성
```

### 순수 함수만 CTFE 가능

CTFE 함수는 순수(pure)해야 한다. 전역 변수 쓰기, I/O, 시스템 호출, 무작위성은 허용되지 않는다. 이 제약이 CTFE 결과의 결정론적 재현성을 보장한다.

---

## 정리

CTFE는 "런타임 성능을 얻되 코드는 가독성 있게 작성하라"는 현대 프로그래밍의 이상을 실현하는 기술이다. C++의 `constexpr`은 광범위한 적용이 가능하고, Rust의 `const fn`은 안전성을 최우선으로 하며, Zig의 `comptime`은 타입 시스템과의 통합으로 가장 강력한 메타프로그래밍을 제공한다.

룩업 테이블 생성, 컴파일 타임 검증, 타입 안전한 DSL — 이 모든 것을 CTFE로 달성할 수 있다. 단, 컴파일 시간과의 트레이드오프를 항상 염두에 두자.

## 참고 자료

- [Wikipedia - Compile-time function execution](https://en.wikipedia.org/wiki/Compile-time_function_execution)
- [Rust Reference - Constant evaluation](https://doc.rust-lang.org/reference/const_eval.html)
- [GCC 문서 - constexpr](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html)
- [Zig 공식 문서 - comptime](https://ziglang.org/documentation/master/#comptime)
