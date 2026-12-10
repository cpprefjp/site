# annotations_of_with_type
* meta[meta header]
* std::meta[meta namespace]
* function[meta id-type]
* cpp26[meta cpp]

```cpp
namespace std::meta {
  consteval std::vector<info> annotations_of_with_type(info item, info type);
}
```
* info[link info.md]

## 概要
宣言に付加された指定した型のアノテーションのみを取得する。


## 戻り値
`item`に付加されたアノテーションのうち、型が`type`に一致するもののリフレクションを格納した[`std::vector`](/reference/vector/vector.md)オブジェクトを返す。


## 例外
以下のすべてを満たさない場合、[`std::meta::exception`](exception.md)例外を送出する：

- [`annotations_of`](annotations_of.md)`(item)`の評価が例外を送出しないこと
- [`dealias`](dealias.md)`(type)`が型を表し、かつ[`is_complete_type`](is_complete_type.md)`(type)`が`true`であること


## 例
```cpp example
#include <meta>
#include <print>

struct Name { const char* value; };

struct [[=Name{std::define_static_string("点")}, =42]] Point {
  [[=Name{std::define_static_string("x座標")}]] int x;
  [[=Name{std::define_static_string("y座標")}]] int y;
};

int main() {
  static_assert(std::meta::annotations_of_with_type(^^Point, ^^Name).size() == 1);
  template for (constexpr auto a :
      std::define_static_array(
          std::meta::annotations_of_with_type(^^Point, ^^Name))) {
    // constant_of()で値のリフレクションを取り出してからスプライスする
    std::println("{}", [:std::meta::constant_of(a):].value);
  }
}
```
* std::meta::constant_of[link constant_of.md]

### 出力
```
点
```


## バージョン
### 言語
- C++26

### 処理系
- [Clang](/implementation.md#clang): ??
- [GCC](/implementation.md#gcc): 16 (`-freflection` オプション指定), 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): ??


## 関連項目
- [`annotations_of`](annotations_of.md)
- [`is_annotation`](is_annotation.md)


## 参照
- [P3394R4 Annotations for Reflection](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3394r4.html)
- [LWG Issue 4428. Metafunctions should not be defined in terms of constant subexpressions](https://cplusplus.github.io/LWG/issue4428)
    - C++26で、この関数がエラー報告を例外ベースに移行したことに伴い、例外を送出する条件（Throws節）の文言が明確化された
