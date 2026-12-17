# clmul
* numeric[meta header]
* std[meta namespace]
* function template[meta id-type]
* cpp29[meta cpp]

```cpp
namespace std {
  template <class T>
  constexpr T clmul(T x, T y) noexcept; // C++29
}
```

## 概要
キャリーなし乗算 (carry-less multiplication) `x * y`を計算し、結果の下位半分を返す。

キャリーなし乗算は、通常の乗算から桁上がり (carry) を取り除いた演算である。部分積の加算を排他的論理和`^`で行うもので、2を法とする体 GF(2) 上の多項式乗算に相当する。CRCの計算や暗号 (AES-GCMなど) の実装で使われる。

型`T`の幅を`N`とすると、キャリーなし乗算の結果は`2N`ビットになりうる。本関数が返すのはそのうちの下位`N`ビットだけで、上位`N`ビットは捨てられる。結果全体が必要な場合は[`widening_clmul()`](widening_clmul.md)を使用する。


## テンプレートパラメータ制約
`T`が符号なし整数型であること。


## 戻り値
[`widening_clmul`](widening_clmul.md)`(x, y)`が返す`2N`ビットの結果のうち、下位`N`ビット。


## 例外
投げない


## 例
```cpp example
#include <cstdint>
#include <numeric>
#include <print>

int main()
{
  std::uint8_t x = 0b00001011;
  std::uint8_t y = 0b00000011;

  // 部分積 (0b1011 << 0) と (0b1011 << 1) を排他的論理和で足し合わせる
  //   0b00001011
  // ^ 0b00010110
  // = 0b00011101
  std::println("{:08b}", std::clmul(x, y));
}
```
* std::clmul[color ff0000]

### 出力
```
00011101
```


## バージョン
### 言語
- C++29

### 処理系
- [Clang](/implementation.md#clang): 24 [mark verified]
- [GCC](/implementation.md#gcc): 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 関連項目
- [`std::widening_clmul`](widening_clmul.md)
- [`std::wide_result`](wide_result.md)
- [`std::simd::clmul`](/reference/simd/clmul.md)


## 参照
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で、この関数が追加された
