# annotations_of
* meta[meta header]
* std::meta[meta namespace]
* function[meta id-type]
* cpp26[meta cpp]

```cpp
namespace std::meta {
  consteval std::vector<info> annotations_of(info item);
}
```
* info[link info.md]

## 概要
宣言に付加されたすべてのアノテーションのリフレクションを取得する。


## 戻り値
`item`に付加されたすべてのアノテーションのリフレクションを格納した[`std::vector`](/reference/vector/vector.md)オブジェクトを返す。


## 例外
`item`が、型・型エイリアス・変数・関数・関数パラメータ・名前空間・列挙子・直接基底クラス関係・非静的メンバ変数のいずれをも表さない場合、[`std::meta::exception`](exception.md)例外を送出する。


## 例
```cpp example
#include <meta>
#include <print>

struct Label { const char* text; };

struct [[=Label{std::define_static_string("my struct")}, =42]] S {};

int main() {
  static constexpr auto annots = std::define_static_array(std::meta::annotations_of(^^S));
  // annotsはconsteval-only型のため、実行時に使うにはサイズなどを
  // 定数式としてあらかじめ取り出しておく必要がある
  constexpr std::size_t count = annots.size();
  std::println("アノテーション数: {}", count);

  template for (constexpr auto a : annots) {
    // アノテーションの型名を出力
    std::println("  型: {}", std::meta::display_string_of(std::meta::type_of(a)));

    // 型ごとに値を取り出して出力
    // アノテーションは値のリフレクションではないため、
    // constant_of()で値を取り出してからスプライスする
    if constexpr (std::meta::type_of(a) == ^^const Label) {
      std::println("  値: {}", [:std::meta::constant_of(a):].text);
    } else if constexpr (std::meta::type_of(a) == ^^int) {
      std::println("  値: {}", [:std::meta::constant_of(a):]);
    }
  }
}
```
* std::meta::display_string_of[link display_string_of.md]
* std::meta::type_of[link type_of.md]
* std::meta::constant_of[link constant_of.md]

### 出力
```
アノテーション数: 2
  型: const Label
  値: my struct
  型: int
  値: 42
```


## バージョン
### 言語
- C++26

### 処理系
- [Clang](/implementation.md#clang): ??
- [GCC](/implementation.md#gcc): 16 (`-freflection` オプション指定), 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): ??


## 関連項目
- [`annotations_of_with_type`](annotations_of_with_type.md)
- [`is_annotation`](is_annotation.md)


## 参照
- [P3394R4 Annotations for Reflection](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3394r4.html)
