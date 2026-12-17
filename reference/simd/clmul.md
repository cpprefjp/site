# clmul
* simd[meta header]
* std::simd[meta namespace]
* function template[meta id-type]
* cpp29[meta cpp]

```cpp
namespace std::simd {
  template<simd-integral V>
  constexpr V clmul(const V& a, const V& b) noexcept;                  // (1) C++29

  template<simd-integral V>
  constexpr V clmul(const deduced-vec-t<V>& a, const V& b) noexcept;   // (2) C++29

  template<simd-integral V>
  constexpr V clmul(const V& a, const deduced-vec-t<V>& b) noexcept;   // (3) C++29
}
```
* simd-integral[link /reference/simd/simd-integral.md]
* deduced-vec-t[link /reference/simd/deduced-vec-t.md]

## 概要
符号なし整数要素をもつ[`basic_vec`](basic_vec.md)の各要素に対して、[`<numeric>`](/reference/numeric.md)ヘッダの[`std::clmul`](/reference/numeric/clmul.md)を要素ごとに適用する。

- (1) : 両辺を基本型で受け取る
- (2), (3) : 一方の引数をスカラーで受け取れるオーバーロード


## テンプレートパラメータ制約
- `V::value_type`が符号なし整数型であること


## 戻り値
`i`番目の要素が[`std::clmul`](/reference/numeric/clmul.md)`(a[i], b[i])`で初期化された[`basic_vec`](basic_vec.md)オブジェクトを返す。


## 例外
投げない


## 例
```cpp example
#include <simd>
#include <print>
#include <cstdint>

namespace simd = std::simd;

int main()
{
  // {0b0001, 0b0010, 0b0011, 0b0100}
  simd::vec<std::uint8_t, 4> v {[](int i) {
    return static_cast<std::uint8_t>(i + 1);
  }};

  // 各要素に 0b0011 をキャリーなし乗算する
  simd::vec<std::uint8_t, 4> r = simd::clmul(v, std::uint8_t{0b0011});

  for (int i = 0; i < v.size(); ++i) {
    std::println("{:08b} -> {:08b}", v[i], r[i]);
  }
}
```
* simd::clmul[color ff0000]

### 出力
```
00000001 -> 00000011
00000010 -> 00000110
00000011 -> 00000101
00000100 -> 00001100
```


## バージョン
### 言語
- C++29

### 処理系
- [Clang](/implementation.md#clang): 23 [mark noimpl]
- [GCC](/implementation.md#gcc): 16.1 [mark noimpl]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 関連項目
- [`std::clmul`](/reference/numeric/clmul.md)


## 参照
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で、`<numeric>`ヘッダにスカラー版、`<simd>`ヘッダに`std::simd`版が追加された
