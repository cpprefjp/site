# operator<=>
* numeric[meta header]
* std[meta namespace]
* wide_result[meta class]
* function[meta id-type]
* cpp29[meta cpp]

```cpp
friend constexpr strong_ordering operator<=>(const wide_result&, const wide_result&) = default; // C++29
```

## 概要
2つの[`wide_result`](../wide_result.md)オブジェクトの三方比較をする。


## 戻り値
メンバ変数を宣言順（上位半分、下位半分）に比較した結果を返す。すなわち、まず上位半分を比較し、等しい場合に下位半分を比較する。


## 例外
投げない


## 備考
- この演算子により、`operator<`、`operator<=`、`operator>`、`operator>=`が使用可能になる


## 例
```cpp example
#include <compare>
#include <cstdint>
#include <numeric>
#include <print>

int main()
{
  std::wide_result<std::uint8_t> a{0b00000001, 0b00000010};
  std::wide_result<std::uint8_t> b{0b00000001, 0b00000011};

  std::println("{}", a < b);
  std::println("{}", (a <=> b) == std::strong_ordering::less);
}
```
* std::wide_result[link ../wide_result.md]

### 出力
```
true
true
```


## バージョン
### 言語
- C++29

### 処理系
- [Clang](/implementation.md#clang): 24 [mark verified]
- [GCC](/implementation.md#gcc): 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 関連項目
- [`operator==`](op_equal.md)


## 参照
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で、この演算子が追加された
