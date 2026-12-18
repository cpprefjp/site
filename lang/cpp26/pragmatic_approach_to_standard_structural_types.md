# 標準ライブラリの型を構造的型として指定できるようにする [P3861R1]
* cpp26[meta cpp]

<!-- start lang caution -->

このページはC++26に採用される見込みの言語機能の変更を解説しています。

のちのC++規格でさらに変更される場合があるため[関連項目](#relative-page)を参照してください。

<!-- last lang caution -->

## 概要
C++26では、以下の標準ライブラリのクラスを[構造的型 (structural type)](/lang/cpp20/class_types_in_non-type_template_parameters.md)として指定し、これらの型のオブジェクトを定数テンプレートパラメータ (constant template parameter) として使用できるようにする。

- [`std::string_view`](/reference/string_view/basic_string_view.md)
- [`std::span`](/reference/span/span.md)
- [`std::tuple`](/reference/tuple/tuple.md)
- [`std::optional`](/reference/optional/optional.md)
- [`std::variant`](/reference/variant/variant.md)

```cpp
inline constexpr char hello[] = "hello";

template <std::string_view S>
struct Tagged {};

// C++23まで: std::string_viewはメンバ変数が公開されていないためコンパイルエラー
// C++26: OK
Tagged<std::string_view{hello}> x;

// 波カッコ初期化で型名を省略してもよい
Tagged<{hello}> y;
```

構造的型は「すべての基本クラスと非静的メンバ変数が`public`であるリテラルクラス型」として定義されていたため、実装の詳細を隠蔽している標準ライブラリの型は構造的型に分類されなかった。C++26では構造的型の分類に「ライブラリ節が構造的型として指定したクラス型」を追加し、規格が個別に指定した型を構造的型として扱えるようにする。


## 仕様
構造的型の分類に、「ライブラリ節が構造的型として指定したクラス型」という項目が追加される。

構造的型として指定される標準ライブラリの型と、2つの値`x`と`y`がテンプレート引数として同値 (template-argument-equivalent) となる条件は、以下のとおりである：

| 型 | 構造的型となる条件 | テンプレート引数として同値となる条件 |
|----|--------------------|--------------------------------------|
| [`std::basic_string_view<charT, traits>`](/reference/string_view/basic_string_view.md) | 常に | `x.size()`と`y.size()`、`x.data()`と`y.data()`がそれぞれテンプレート引数として同値であること |
| [`std::span<ElementType, Extent>`](/reference/span/span.md) | 常に | `x.size()`と`y.size()`、`x.data()`と`y.data()`がそれぞれテンプレート引数として同値であること |
| [`std::tuple<Types...>`](/reference/tuple/tuple.md) | `Types`のすべての型が構造的型であること | すべての`I`について、`Types...[I]`が参照型であれば`get<I>(x)`と`get<I>(y)`が同一のオブジェクトもしくは関数を指すこと。そうでなければ`get<I>(x)`と`get<I>(y)`が参照するオブジェクトがテンプレート引数として同値であること |
| [`std::optional<T>`](/reference/optional/optional.md) | `T`が構造的型であること | `x.has_value()`と`y.has_value()`がともに`false`であるか、ともに`true`でありかつ保持している値がテンプレート引数として同値であること |
| [`std::optional<T&>`](/reference/optional/optional.md) | 常に | `x.has_value()`と`y.has_value()`がともに`false`であるか、ともに`true`でありかつ`*x`と`*y`が同一のオブジェクトもしくは関数を指すこと |
| [`std::variant<Types...>`](/reference/variant/variant.md) | `Types`のすべての型が構造的型であること | `x.index() == y.index()`が`true`であり、かつ`x.valueless_by_exception()`が`true`であるか、`I`を`x.index()`として`get<I>(x)`と`get<I>(y)`が参照するオブジェクトがテンプレート引数として同値であること |

[`std::basic_string_view`](/reference/string_view/basic_string_view.md)と[`std::span`](/reference/span/span.md)は、参照先の列を指すポインタとその長さによって同値性が判定される。文字列の内容や要素の値が等しくても、指しているオブジェクトが異なれば同値とはならない。


## 備考
- [`std::pair`](/reference/utility/pair.md)と[`std::array`](/reference/array/array.md)は、メンバ変数が公開されているため、この機能の追加以前から構造的型である
- [`std::string`](/reference/string/basic_string.md)と[`std::vector`](/reference/vector/vector.md)は、定数式での記憶域の確保を定数テンプレートパラメータとして持ち越す仕組み (non-transient allocation) が必要となるため、この機能の対象には含まれていない
- 文字列リテラルから直接`T<std::string_view("")>`のように書けるようにはならない。定数テンプレートパラメータとして渡すには、上記の例のように静的な記憶域を持つ配列を経由する必要がある
- テンプレート引数には波カッコ初期化を直接書けるため、`Tagged<std::string_view{hello}>`は`Tagged<{hello}>`とも書ける


## 例
```cpp example
#include <print>
#include <concepts>
#include <string_view>
#include <span>
#include <tuple>
#include <optional>
#include <variant>

inline constexpr char hello1[] = "hello";
inline constexpr char hello2[] = "hello";
inline constexpr int data1[] = {1, 2, 3};

template <std::string_view S>
struct Tagged {
  static void print() { std::println("{}", S); }
};

template <std::span<const int> S>
struct Sum {
  static constexpr int value = [] { int s = 0; for (int x : S) s += x; return s; }();
};

template <std::tuple<int, char> T>
struct Config {
  static void print() { std::println("{} {}", std::get<0>(T), std::get<1>(T)); }
};

template <std::optional<int> O>
struct Limit {
  static void print() { if (O) std::println("limit={}", *O); else std::println("no limit"); }
};

template <std::variant<int, const char*> V>
struct Value {
  static void print() { std::visit([](auto x) { std::println("{}", x); }, V); }
};

int main() {
  // テンプレート引数は、型名を明示しても、波カッコ初期化で型名を省略してもよい
  Tagged<std::string_view{hello1}>::print();
  Tagged<{hello1}>::print();

  std::println("{}", Sum<std::span<const int>{data1}>::value);
  Config<std::tuple<int, char>{1, 'a'}>::print();
  Limit<std::optional<int>{10}>::print();
  Limit<std::optional<int>{}>::print();
  Value<std::variant<int, const char*>{42}>::print();

  // 同値性はポインタの値によって判定されるため、
  // 同じ内容の別の配列を指すstring_viewは同値とならない
  std::println("{}", std::same_as<Tagged<std::string_view{hello1}>, Tagged<std::string_view{hello2}>>);
  std::println("{}", std::same_as<Tagged<std::string_view{hello1}>, Tagged<std::string_view{hello1}>>);
}
```
* std::get[link /reference/tuple/tuple/get.md]
* std::visit[link /reference/variant/visit.md]
* std::same_as[link /reference/concepts/same_as.md]

### 出力
```
hello
hello
6
1 a
limit=10
no limit
42
false
true
```


## この機能が必要になった背景・経緯
C++26で導入された[リフレクション](reflection.md)では、型や名前の情報を定数として扱うことが多く、[`std::string_view`](/reference/string_view/basic_string_view.md)や[`std::span`](/reference/span/span.md)といった標準ライブラリの型を定数テンプレートパラメータとして渡したい場面が頻繁に現れる。しかし、これらの型はメンバ変数を公開していないため構造的型に分類されず、テンプレート引数として渡せなかった。

任意のユーザー定義型を構造的型にするには、その表現が正規化されていること (canonicalization) をコンパイラが保証する仕組みが必要であり、これは容易に解決できる問題ではない。一方で、標準ライブラリの型については規格自身が表現と同値性を規定できるため、個別に構造的型として指定するという方法が取れる。

この機能は、将来的により一般的な言語機能による解決が得られるまでの暫定的な措置として、C++26の各国コメント FR-014-160 および FI-096 への部分的な回答として採択された。


## <a id="relative-page" href="#relative-page">関連項目</a>
- [C++20 非型テンプレートパラメータとしてクラス型を許可する](/lang/cpp20/class_types_in_non-type_template_parameters.md)
- [C++26 リフレクション](reflection.md)


## 参照
- [P2308R1 Template parameter initialization](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2308r1.html)
    - C++26で、テンプレート引数として波カッコ初期化を直接書けるようになった
- [P3861R1 Pragmatic approach to standard structural types](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3861r1.pdf)
