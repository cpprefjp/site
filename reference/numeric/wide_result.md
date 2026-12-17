# wide_result
* numeric[meta header]
* std[meta namespace]
* class template[meta id-type]
* cpp29[meta cpp]

```cpp
namespace std {
  template <class T>
  class wide_result;
}
```

## 概要
`wide_result`は、型`T`の2倍の幅をもつ整数値を、`T`の値2つに分けて表すクラスである。型`T`の幅を`N`とすると、`2N`ビットの値のうち下位`N`ビットを[`low()`](wide_result/low.md)が、残りの上位`N`ビットを[`high()`](wide_result/high.md)が返す。

[`widening_clmul()`](widening_clmul.md)の戻り値型として使用する。型`T`の値2つの[キャリーなし乗算](clmul.md)の結果は`T`の幅に収まらないことがあるため、より広い整数型を要求する代わりに、結果を`T`の値2つに分けて保持する。


## 適格要件
`T`が符号なし整数型であること。


## メンバ関数
### 構築・破棄

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`(constructor)`](wide_result/op_constructor.md) | コンストラクタ | C++29 |

### 値の取得

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`high`](wide_result/high.md) | 上位半分のビットを取得する | C++29 |
| [`low`](wide_result/low.md)   | 下位半分のビットを取得する | C++29 |


## 非メンバ（*Hidden friends*）関数

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`operator==`](wide_result/op_equal.md)             | 等値比較 | C++29 |
| [`operator<=>`](wide_result/op_compare_3way.md)     | 三方比較 | C++29 |


## 備考
- この型の特殊化は、スタンダードレイアウト型かつトリビアルコピー可能型である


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
  std::println("{:08b}", r.low());

  // 上位半分と下位半分を直接指定して構築することもできる
  std::println("{}", r == std::wide_result<std::uint8_t>{0b01010101, 0b01010101});
}
```
* std::wide_result[color ff0000]
* std::widening_clmul[link widening_clmul.md]
* high()[link wide_result/high.md]
* low()[link wide_result/low.md]

### 出力
```
01010101
01010101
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
- [`std::clmul`](clmul.md)
- [`std::widening_clmul`](widening_clmul.md)


## 参照
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で、このクラスが追加された
