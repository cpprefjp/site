# high
* numeric[meta header]
* std[meta namespace]
* wide_result[meta class]
* function[meta id-type]
* cpp29[meta cpp]

```cpp
constexpr T high() const noexcept; // C++29
```

## 概要
保持している値の上位半分を取得する。型`T`の幅を`N`とすると、`2N`ビットの値のうち上位`N`ビットにあたる。


## 戻り値
[コンストラクタ](op_constructor.md)で指定された上位半分の値、または[`std::widening_clmul()`](../widening_clmul.md)が格納した上位`N`ビット。


## 例外
投げない


## 例
```cpp example
#include <cstdint>
#include <numeric>
#include <print>

int main()
{
  std::wide_result<std::uint8_t> r = std::widening_clmul(std::uint8_t{0b11111111},
                                                         std::uint8_t{0b11111111});

  std::println("{:08b}", r.high());
}
```
* high()[color ff0000]
* std::wide_result[link ../wide_result.md]
* std::widening_clmul[link ../widening_clmul.md]

### 出力
```
01010101
```


## バージョン
### 言語
- C++29

### 処理系
- [Clang](/implementation.md#clang): 24 [mark verified]
- [GCC](/implementation.md#gcc): 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 関連項目
- [`low`](low.md) : 下位半分のビットを取得する


## 参照
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で、このメンバ関数が追加された
