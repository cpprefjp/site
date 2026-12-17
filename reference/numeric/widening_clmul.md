# widening_clmul
* numeric[meta header]
* std[meta namespace]
* function template[meta id-type]
* cpp29[meta cpp]

```cpp
namespace std {
  template <class T>
  constexpr wide_result<T> widening_clmul(T x, T y) noexcept; // C++29
}
```
* wide_result[link wide_result.md]

## 概要
[キャリーなし乗算](clmul.md) `x * y`を、結果を切り捨てずに計算する。

型`T`の幅を`N`とすると、型`T`の値2つのキャリーなし乗算の結果は`2N`ビットになりうる。本関数はその結果全体を、下位`N`ビットと上位`N`ビットの2つに分けた[`wide_result`](wide_result.md)として返す。


## テンプレートパラメータ制約
`T`が符号なし整数型であること。


## 戻り値
型`T`の幅を`N`とする。整数`x`、`y`の`i`番目の最下位ビットをそれぞれ`x[i]`、`y[i]`と表記するとき、幅`2N`の整数`c`の各ビットは以下で与えられる。

```
c[i] = x[0] & y[i] ^ x[1] & y[i-1] ^ … ^ x[i] & y[0]
```

この`c`を保持する[`wide_result`](wide_result.md)`<T>`オブジェクトを返す。戻り値の[`low()`](wide_result/low.md)は`c`の下位`N`ビット、[`high()`](wide_result/high.md)は残りの上位`N`ビットとなる。


## 例外
投げない


## 例
```cpp example
#include <cstdint>
#include <numeric>
#include <print>

int main()
{
  std::uint8_t x = 0b11111111;

  std::wide_result<std::uint8_t> r = std::widening_clmul(x, x);
  std::println("{:08b} {:08b}", r.high(), r.low());
}
```
* std::widening_clmul[color ff0000]
* std::wide_result[link wide_result.md]
* high()[link wide_result/high.md]
* low()[link wide_result/low.md]

### 出力
```
01010101 01010101
```


## バージョン
### 言語
- C++29

### 処理系
- [Clang](/implementation.md#clang): 24 [mark verified]
- [GCC](/implementation.md#gcc): 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 関連項目
- [`std::clmul`](clmul.md)
- [`std::wide_result`](wide_result.md)


## 参照
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で、この関数が追加された
