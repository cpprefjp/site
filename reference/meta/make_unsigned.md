# make_unsigned
* meta[meta header]
* std::meta[meta namespace]
* function[meta id-type]
* cpp26[meta cpp]

```cpp
namespace std::meta {
  consteval info make_unsigned(info type);
}
```
* info[link info.md]

## 概要
型を対応する符号なし整数型に変換する。[`std::make_unsigned`](/reference/type_traits/make_unsigned.md)に対応する。


## 戻り値
`type`が表す型に対して[`std::make_unsigned`](/reference/type_traits/make_unsigned.md)相当の変換を適用した結果の型のリフレクションを返す。


## 例外
`type`が型を表さない場合、または`type`が（`bool`を除く）整数型・列挙型のいずれも表さない（対応する`std::make_unsigned<T>`の要件に違反しメンバ型`type`が得られない）場合、[`std::meta::exception`](exception.md)例外を送出する。


## 例
```cpp example
#include <meta>

int main() {
  static_assert(std::meta::make_unsigned(^^int) == ^^unsigned int);
}
```

### 出力
```
```


## バージョン
### 言語
- C++26

### 処理系
- [Clang](/implementation.md#clang): ??
- [GCC](/implementation.md#gcc): 16 (`-freflection` オプション指定), 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): ??


## 関連項目
- [`std::make_unsigned`](/reference/type_traits/make_unsigned.md)


## 参照
- [P2996R13 Reflection for C++26](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html)
