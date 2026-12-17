# コンストラクタ
* numeric[meta header]
* std[meta namespace]
* wide_result[meta class]
* function[meta id-type]
* cpp29[meta cpp]

```cpp
constexpr wide_result(T high, T low) noexcept; // C++29
```

## 概要
上位半分のビット`high`と下位半分のビット`low`を指定して[`wide_result`](../wide_result.md)オブジェクトを構築する。

デフォルトコンストラクタは宣言されていないため、このコンストラクタでのみ構築できる。


## 効果
[`high()`](high.md)が`high`を、[`low()`](low.md)が`low`を返すオブジェクトを構築する。


## 例外
投げない


## 例
```cpp example
#include <cstdint>
#include <numeric>
#include <print>

int main()
{
  std::wide_result<std::uint8_t> r{0b00000001, 0b00000010};

  std::println("{:08b} {:08b}", r.high(), r.low());
}
```
* std::wide_result[link ../wide_result.md]
* high()[link high.md]
* low()[link low.md]

### 出力
```
00000001 00000010
```


## バージョン
### 言語
- C++29

### 処理系
- [Clang](/implementation.md#clang): 24 [mark verified]
- [GCC](/implementation.md#gcc): 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 参照
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で、このコンストラクタが追加された
