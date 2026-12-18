# 静的リフレクション [P2996R13]
* cpp26[meta cpp]

<!-- start lang caution -->

このページはC++26に採用される見込みの言語機能の変更を解説しています。

のちのC++規格でさらに変更される場合があるため[関連項目](#relative-page)を参照してください。

<!-- last lang caution -->

## 概要
C++26では、コンパイル時にプログラムの構造を検査・操作できる「静的リフレクション (static reflection)」機能を導入する。

この機能は以下の要素で構成される：

- **リフレクション演算子`^^`** : 型、名前空間、変数、関数、メンバなどのプログラム要素から、その情報を表すコンパイル時の値（リフレクション）を生成する
- **スプライス演算子`[: :]`** : リフレクションをプログラム要素（型、式、テンプレート引数など）に変換して挿入する
- **`std::meta::info`型** : リフレクションを表すスカラ型。構造的型 (structural type) であり、定数テンプレートパラメータとして使用できる
- **`<meta>`ヘッダ** : リフレクションを操作するためのメタ関数群を提供する新しいヘッダ
- **`consteval`ブロック** : `consteval { ... }`によるコンパイル時副作用の実行
- **アノテーション** : 宣言にコンパイル時定数を付加し、リフレクションで取得できる機構
- **関数パラメータのリフレクション** : 関数の仮引数の型、名前、デフォルト引数の有無などをリフレクションで取得できる

```cpp
#include <meta>
#include <print>

enum class Color { red, green, blue };

// 列挙値を文字列に変換する汎用関数
template <typename E>
  requires std::is_enum_v<E>
constexpr std::string_view to_string(E value) {
  // 型Eから列挙子のリストを取得
  template for (constexpr auto e : std::define_static_array(std::meta::enumerators_of(^^E))) {
    if (value == [:e:]) {
      return std::meta::identifier_of(e); // 列挙子の名前を文字列として取得
    }
  }
  return "<unknown>";
}

int main() {
  std::println("{}", to_string(Color::red));    // "red"
  std::println("{}", to_string(Color::green));  // "green"
  std::println("{}", to_string(Color::blue));   // "blue"
}
```
* std::is_enum_v[link /reference/type_traits/is_enum.md]
* std::meta::enumerators_of[link /reference/meta/enumerators_of.md]
* std::meta::identifier_of[link /reference/meta/identifier_of.md]


## リフレクション演算子`^^`
`^^`は前置の単項演算子であり、プログラム要素から[`std::meta::info`](/reference/meta/info.md)型の値を生成する。

```cpp
constexpr auto r1 = ^^int;           // 型のリフレクション
constexpr auto r2 = ^^std;           // 名前空間のリフレクション
constexpr auto r3 = ^^::;            // グローバル名前空間のリフレクション
constexpr auto r4 = ^^std::vector;   // テンプレートのリフレクション
```

リフレクションできる対象と、取得できる主な情報：

| 対象 | 構文例 | 取得できる情報 |
|------|--------|----------------|
| 型 | `^^int`, `^^std::string` | 名前、サイズ、アライメント、型特性、メンバ一覧、基底クラス一覧 |
| 名前空間 | `^^std`, `^^::` | 名前、メンバ一覧 |
| 変数 | `^^x` | 名前、型、記憶域期間、リンケージ |
| 関数 | `^^f` | 名前、戻り値型、パラメータ一覧、`noexcept`の有無 |
| メンバ変数 | `^^S::m` | 名前、型、オフセット、アクセス指定子、ビットフィールドの有無 |
| 列挙子 | `^^Color::red` | 名前、値、所属する列挙型 |
| テンプレート | `^^std::vector` | 名前、テンプレート引数の置換 |
| 基底クラス関係 | [`bases_of()`](/reference/meta/bases_of.md)経由 | 基底クラスの型、アクセス指定子、`virtual`の有無 |
| 関数パラメータ | [`parameters_of()`](/reference/meta/parameters_of.md)経由 | 名前、型、デフォルト引数の有無、明示的オブジェクトパラメータか |
| アノテーション | [`annotations_of()`](/reference/meta/annotations_of.md)経由 | 型、値（スプライスで取得）、ソース位置 |

### オーバーロードされた関数のリフレクション
`^^f`で関数`f`をリフレクションする場合、`f`がオーバーロードされていると不適格となる。`^^`はオーバーロード集合ではなく単一の関数を対象とする。

```cpp
void f(int);
void f(double);

// constexpr auto r = ^^f;  // エラー: fはオーバーロードされている
```

オーバーロードされた関数がクラスのメンバ関数である場合、個々のオーバーロードを取得するには[`members_of()`](/reference/meta/members_of.md)を使用する。`members_of()`は各オーバーロードを個別のリフレクションとして返す。

```cpp
struct S {
  void f(int);
  void f(double);
};

consteval {
  // members_of()で個々のオーバーロードを取得
  auto members = std::meta::members_of(
      ^^S, std::meta::access_context::unchecked());
  // フィルタリングで特定のオーバーロードを選択できる
}
```
* std::meta::members_of[link /reference/meta/members_of.md]
* std::meta::access_context[link /reference/meta/access_context.md]
* unchecked[link /reference/meta/access_context/unchecked.md]

非メンバ関数（名前空間スコープの関数）の場合、オーバーロード集合そのものをリフレクションとして取得する手段は存在しない。そのため、非メンバ関数でオーバーロード集合から特定のオーバーロードを扱いたい場合は、関数ポインタ型にキャストして型を明示するなどの手段が必要となる。汎用的に関数のオーバーロードをリフレクションで扱いたい場合は、クラスのメンバ関数として定義することが必要になる。

また、スプライスで関数のリフレクションを式に変換する場合、オーバーロード解決は行われず、そのリフレクションが表す特定の関数が直接使用される。


### using宣言を通したリフレクション
`using`宣言で導入された名前に`^^`を適用できるのは、その`using`宣言がそれ自身の名前空間スコープへ宣言を引き上げている場合に限られる。得られるリフレクションは、`using`宣言そのものではなく、それが指している本来の宣言を表す。

```cpp
namespace NS {
  void f();
  using NS::f;
}

constexpr std::meta::info r = ^^NS::f; // OK: rは void NS::f() を表す
```

正確には、*using-declarator* `U`が次の条件をすべて満たすとき、`U`はリフレクション透過 (*reflection-transparent*) であるという。`^^`の対象を名前探索した結果が*using-declarator*で置き換えられた宣言であった場合、その*using-declarator*はリフレクション透過でなければならず、そうでなければ不適格となる。

- `U`が名前空間に関連付けられたスコープに属していること
- `U`が指す宣言`D`のそれぞれについて、
    - `U`のターゲットスコープが`D`のターゲットスコープと同じか、それを包含していること
    - `U`の位置と`D`のターゲットスコープの間に介在するスコープがある場合、それらがすべてインライン名前空間または無名名前空間に関連付けられていること

```cpp
namespace NS {
  enum class Enum1 { E1 };
  using Enum1::E1;                    // リフレクション透過でない

  inline namespace Inline {
    void f();
  }
  inline namespace Sibling {
    using Inline::f;                  // リフレクション透過でない
  }
  using Sibling::f;                   // リフレクション透過

  void g();
  using NS::g;                        // リフレクション透過

  inline namespace Inline2 {
    using NS::g;                      // リフレクション透過でない
  }
}

constexpr auto R1 = ^^NS::f;          // OK
constexpr auto R2 = ^^NS::g;          // OK

constexpr auto R3 = ^^NS::E1;         // エラー: リフレクション透過でない
constexpr auto R4 = ^^NS::Sibling::f; // エラー: リフレクション透過でない
constexpr auto R5 = ^^NS::Inline2::g; // エラー: リフレクション透過でない
```

内側のインライン名前空間や無名名前空間にある宣言を外側の名前空間へ引き上げる`using`宣言はリフレクション透過になるが、その逆に外側の宣言を内側へ持ち込むものはならない。列挙子を`using`宣言で取り込む場合は、列挙型のスコープが名前空間ではないためリフレクション透過にならない。

クラススコープの`using`宣言もリフレクション透過にならない。一方、名前探索の結果が*using-declarator*で置き換えられた宣言でなければ、基底クラスが関わっていても`^^`を適用できる。

```cpp
struct A { struct S {}; };
struct B : A { using A::S; };
constexpr std::meta::info r1 = ^^B::S;  // エラー: A::Sがusing宣言を通して見つかる

struct C : virtual B { struct S {}; };
struct D : virtual B, C {};
D::S s;                                 // OK: C::Sを指す
constexpr std::meta::info r2 = ^^D::S;  // OK: C::Sはusing宣言を通して見つかったものではない
```

この規則はC++26のDISに対するNBコメント (FI-067) への対応として、あとから緩和されたものである。当初は`using`宣言で導入された名前への`^^`をすべて不適格としていたが、libstdc++の`std`モジュールが`export namespace std { using std::basic_string; ... }`の形で標準ライブラリのエンティティを再エクスポートしているため、`#include`では適格なプログラムが`import std;`に変えると不適格になる問題があった。`using`宣言自体をリフレクションの対象とする「エンティティプロキシ」の導入は、C++29以降で再検討される。


## スプライス演算子`[: :]`
スプライス演算子は、[`std::meta::info`](/reference/meta/info.md)型の値（リフレクション）を受け取り、それが表すプログラム要素（型、式、テンプレート、名前空間）に変換して挿入する。`[:`と`:]`の間には`std::meta::info`型に評価される式を記述する。

```cpp
// 型スプライス：リフレクションが表す型を挿入する
constexpr std::meta::info r = ^^int;
typename[:r:] x = 42; // int x = 42; と等価

// 式スプライス：リフレクションが表す変数や関数を式として挿入する
int value = 10;
constexpr std::meta::info rv = ^^value;
[:rv:] = 20; // value = 20; と等価
```

リフレクションが表す要素の種類に応じて、スプライスの構文が異なる：

| 種類 | 構文 | 用途 |
|------|------|------|
| 型スプライス | `typename[:r:]` | リフレクション`r`が表す型を挿入。型のみの文脈では`typename`を省略可能 |
| 式スプライス | `[:r:]` | リフレクション`r`が表す変数・関数・列挙子などを式として挿入 |
| テンプレートスプライス | `template[:r:]` | リフレクション`r`が表すテンプレートを挿入 |
| 名前空間スプライス | `namespace[:r:]` | リフレクション`r`が表す名前空間を挿入 |

変数を表すリフレクションに対する式スプライスは、対応する式と同じ振る舞いをする。たとえば事前条件式 (`pre`) や事後条件式 (`post`) の中の式は自動的に`const`修飾されるが、式スプライス`[:r:]`の結果も同様に`const`修飾される。

メンバアクセスにもスプライスを使用できる。`obj.[:r:]`の形式で、リフレクション`r`が表すメンバ変数や基底クラスにアクセスする：

```cpp
struct S { int x; int y; };

consteval void example() {
  S s{1, 2};

  static constexpr auto members = std::define_static_array(
    std::meta::nonstatic_data_members_of(
      ^^S, std::meta::access_context::unchecked()));

  int a = s.[:members[0]:];  // s.x と等価。a == 1
  int b = s.[:members[1]:];  // s.y と等価。b == 2
}
```
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context[link /reference/meta/access_context.md]
* unchecked[link /reference/meta/access_context/unchecked.md]

### 基底クラスのサブオブジェクトへのスプライス
基底クラスのリフレクションに対してもメンバアクセスのスプライスを使用できる。これにより、メンバ変数と基底クラスを統一的に扱うことができる。

```cpp
struct Base { int b; };
struct Derived : Base { int d; };

consteval void example() {
  Derived obj{{42}, 100};
  static constexpr auto bases = std::define_static_array(
    std::meta::bases_of(
      ^^Derived, std::meta::access_context::unchecked()));
  Base& base_ref = obj.[:bases[0]:];  // 基底クラスのサブオブジェクトへの参照
}
```
* std::meta::bases_of[link /reference/meta/bases_of.md]
* std::meta::access_context[link /reference/meta/access_context.md]
* unchecked[link /reference/meta/access_context/unchecked.md]

## `std::meta::info`型
[`std::meta::info`](/reference/meta/info.md)型は、リフレクションを表す基本的な型である。

- [`<meta>`](/reference/meta.md)ヘッダで`using info = decltype(^^::);`として定義される。`^^::`はグローバル名前空間のリフレクションを生成する式であり、`decltype`でその型を取得している
- スカラ型であり、クラス型ではない
- `==`と`!=`をサポートするが、順序比較（`<`, `>`, `<=>`）はサポートしない
- 構造的型 (structural type) であり、定数テンプレートパラメータとして使用できる
- consteval-only型であり、実行時には存在できない
    - C++29 : consteval-only型の規則は、[consteval-only値にもとづく規則へ置き換えられた](/lang/cpp29/consteval-only_values.md)。ヌルリフレクションのみを保持する`info`オブジェクトは実行時にも存在できる

```cpp
// 定数テンプレートパラメータとして使用する例
template <std::meta::info R>
using type_of_reflection = typename[:R:];

type_of_reflection<^^int> x = 42;  // int x = 42;
```

2つのリフレクションは、同じエンティティを反映している場合に等値となる。型の別名は、元の型とは区別される：

```cpp
using MyInt = int;
static_assert(^^int != ^^MyInt);                       // 型の別名は区別される
static_assert(^^int == std::meta::dealias(^^MyInt));   // dealias()で元の型を取得
```
* std::meta::dealias[link /reference/meta/dealias.md]


## `<meta>`ヘッダのメタ関数
[`<meta>`](/reference/meta.md)ヘッダは、リフレクションを操作するための多数の`consteval`メタ関数を提供する。名前の取得、エンティティの分類・検査、メンバや基底クラスの列挙、型特性の判定と型変換、テンプレート操作、レイアウト情報の取得、集成体型の動的定義など、広範な機能を備える。

詳細は[`<meta>`ヘッダのリファレンス](/reference/meta.md)を参照。


## `consteval`ブロック
`consteval { ... }`構文により、コンパイル時に副作用のあるコードを実行できる。[`std::meta::define_aggregate()`](/reference/meta/define_aggregate.md)と組み合わせて型を動的に生成する際に使用する。

```cpp
struct S;

consteval {
  // Sを2つのintメンバを持つ集成体として定義
  std::meta::define_aggregate(^^S, {
    std::meta::data_member_spec(^^int, {.name = "x"}),
    std::meta::data_member_spec(^^int, {.name = "y"})
  });
}

S s{1, 2};  // s.x == 1, s.y == 2
```
* std::meta::define_aggregate[link /reference/meta/define_aggregate.md]
* std::meta::data_member_spec[link /reference/meta/data_member_spec.md]


## アノテーション
宣言にコンパイル時定数値を付加し、リフレクションで取得できる機構である。属性とは異なり、ユーザー定義の意味的データを運ぶ。

### 構文
`[[=定数式]]`の構文でアノテーションを付加する。`=`接頭辞により通常の属性と区別される。

```cpp
struct [[=1]] Annotated {
  [[=42, =24]] int value;
};
```

アノテーションの式は構造的型でなければならない。アノテーションの取得には[`annotations_of()`](/reference/meta/annotations_of.md)や[`annotations_of_with_type()`](/reference/meta/annotations_of_with_type.md)メタ関数を使用する。

```cpp
struct Name { const char* value; };

struct [[=Name{std::define_static_string("点")}]] Point {
  [[=Name{std::define_static_string("x座標")}]] int x;
  [[=Name{std::define_static_string("y座標")}]] int y;
};

// メンバのアノテーションを取得
template for (constexpr auto m :
    std::define_static_array(std::meta::nonstatic_data_members_of(^^Point,
        std::meta::access_context::unchecked()))) {
  static constexpr auto annots = std::define_static_array(
    std::meta::annotations_of_with_type(m, ^^Name));
  if constexpr (annots.size() > 0) {
    // アノテーションは値のリフレクションではないため、
    // constant_of()で値を取り出してからスプライスする
    std::println("{}: {}", [:std::meta::constant_of(annots[0]):].value,
                           std::meta::identifier_of(m));
  }
}
// 出力:
// x座標: x
// y座標: y
```
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context[link /reference/meta/access_context.md]
* unchecked[link /reference/meta/access_context/unchecked.md]
* std::meta::annotations_of_with_type[link /reference/meta/annotations_of_with_type.md]
* std::meta::constant_of[link /reference/meta/constant_of.md]


## `define_static_string` / `define_static_array` / `define_static_object`
これらは、コンパイル時に計算した値を静的ストレージに配置し、実行時に使用可能にするための関数群である。これらは`<meta>`ヘッダで提供されるが、`std`名前空間に定義される（`std::meta`名前空間ではない）。

| 関数 | 説明 |
|------|------|
| [`std::define_static_string()`](/reference/meta/define_static_string.md) | コンパイル時文字列を静的ストレージに配置し、ヌル終端の`const CharT*`を返す |
| [`std::define_static_array()`](/reference/meta/define_static_array.md) | コンパイル時配列を静的ストレージに配置し、[`std::span`](/reference/span/span.md)`<const T>`を返す |
| [`std::define_static_object()`](/reference/meta/define_static_object.md) | コンパイル時オブジェクトを静的ストレージに配置し、`const T*`を返す |

### 主な用途
これらの関数は、以下のようなリフレクションの典型的なユースケースで頻繁に使用される。

#### (1) `template for`文のrangeを静的配列に変換する
[`members_of()`](/reference/meta/members_of.md)や[`enumerators_of()`](/reference/meta/enumerators_of.md)などのメタ関数は`std::vector<std::meta::info>`を返すが、`std::vector`は動的メモリ確保を伴うため[`template for`文](/lang/cpp26/expansion_statements.md)のrangeとして直接使用できない。[`std::define_static_array()`](/reference/meta/define_static_array.md)で静的ストレージに配置した[`std::span`](/reference/span/span.md)に変換することで、`template for`文で走査できるようになる。

```cpp
template for (constexpr auto m :
    std::define_static_array(std::meta::nonstatic_data_members_of(^^S,
        std::meta::access_context::unchecked()))) {
  // mを使った処理
}
```
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context::unchecked[link /reference/meta/access_context/unchecked.md]

#### (2) コンパイル時文字列を実行時に返す
コンパイル時に構築した[`std::string`](/reference/string/basic_string.md)や[`std::string_view`](/reference/string_view/basic_string_view.md)は、そのままでは実行時にアクセスできない（一時オブジェクトの寿命が尽きる、または`consteval`型の制約）。[`std::define_static_string()`](/reference/meta/define_static_string.md)で静的ストレージに配置することで、ヌル終端の`const char*`として実行時まで持ち越せる。

ただし、[`identifier_of()`](/reference/meta/identifier_of.md)のように既に`string_view`を返す関数は、そのまま戻り値として返せる場合もある（静的ストレージに存在する識別子の文字列を指すため）。

#### (3) アノテーションの文字列リテラル
アノテーションの式は構造的型でなければならず、文字列リテラルを直接メンバとして持つと寿命の問題が生じる可能性がある。[`std::define_static_string()`](/reference/meta/define_static_string.md)で静的ストレージに配置することで、安全に`const char*`メンバに格納できる。

```cpp
struct Name { const char* value; };
struct [[=Name{std::define_static_string("ラベル")}]] Tagged {};
```

#### (4) コンパイル時に構築したオブジェクトを実行時に参照する
コンパイル時に構築した任意のオブジェクトを静的ストレージに配置し、実行時にポインタで参照するには[`std::define_static_object()`](/reference/meta/define_static_object.md)を使用する。

```cpp
struct Config { int width; int height; };

// コンパイル時に構築したConfigオブジェクトを静的ストレージに配置
constexpr const Config* config = std::define_static_object(Config{1920, 1080});
```


## リフレクションのエラー処理
リフレクションのメタ関数は、不正な入力に対して[`std::meta::exception`](/reference/meta/exception.md)を送出する。定数評価中の例外処理として動作するため、実行時のオーバーヘッドはない。


## 例
### 構造体のメンバを列挙する
```cpp example
#include <meta>
#include <print>
#include <string>

struct Point {
  int x;
  int y;
  std::string name;
};

int main() {
  Point p{10, 20, "origin"};

  template for (constexpr auto m :
      std::define_static_array(std::meta::nonstatic_data_members_of(^^Point,
          std::meta::access_context::unchecked()))) {
    std::println("{}: {}", std::meta::identifier_of(m), p.[:m:]);
  }
}
```
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context[link /reference/meta/access_context.md]
* unchecked[link /reference/meta/access_context/unchecked.md]
* std::meta::identifier_of[link /reference/meta/identifier_of.md]

#### 出力
```
x: 10
y: 20
name: origin
```


### 列挙値を文字列に変換する
```cpp example
#include <meta>
#include <print>
#include <string_view>
#include <type_traits>

enum class Color { red, green, blue };

template <typename E>
  requires std::is_enum_v<E>
constexpr std::string_view to_string(E value) {
  template for (constexpr auto e : std::define_static_array(std::meta::enumerators_of(^^E))) {
    if (value == [:e:]) {
      return std::meta::identifier_of(e);
    }
  }
  return "<unknown>";
}

int main() {
  std::println("{}", to_string(Color::red));
  std::println("{}", to_string(Color::green));
  std::println("{}", to_string(Color::blue));
}
```
* std::is_enum_v[link /reference/type_traits/is_enum.md]
* std::meta::enumerators_of[link /reference/meta/enumerators_of.md]
* std::meta::identifier_of[link /reference/meta/identifier_of.md]

#### 出力
```
red
green
blue
```


### 関数パラメータの名前と型を列挙する
```cpp example
#include <meta>
#include <print>

void process(int id, double value, const char* name) {}

int main() {
  template for (constexpr auto p : std::define_static_array(std::meta::parameters_of(^^process))) {
    std::println("パラメータ: {} (型: {})",
      std::meta::identifier_of(p),
      std::meta::display_string_of(std::meta::type_of(p)));
  }
}
```
* std::meta::parameters_of[link /reference/meta/parameters_of.md]
* std::meta::identifier_of[link /reference/meta/identifier_of.md]
* std::meta::display_string_of[link /reference/meta/display_string_of.md]
* std::meta::type_of[link /reference/meta/type_of.md]

#### 出力
```
パラメータ: id (型: int)
パラメータ: value (型: double)
パラメータ: name (型: const char*)
```


### 任意の型のハッシュ値を自動で求める
リフレクションを使うことで、任意のクラス型に対する汎用的なハッシュ関数を実装できる。以下の例では以下の方針で実装する：

- [`std::hash`](/reference/functional/hash.md)`<T>`が特殊化されていればそれを使う
- 特殊化されていない場合は、クラスのすべてのメンバ変数に対して再帰的にハッシュ値を計算しXORで合成する

これにより、ネストしたクラス型に対しても自動的にハッシュ値を計算できる。

```cpp example
#include <meta>
#include <functional>
#include <string>
#include <print>
#include <concepts>
#include <cstddef>

// std::hash<T>が使用可能かを判定するコンセプト
template <class T>
concept has_std_hash = requires(const T& x) {
  { std::hash<T>{}(x) } -> std::convertible_to<std::size_t>;
};

template <class T>
constexpr std::size_t hash_value(const T& obj) {
  if constexpr (has_std_hash<T>) {
    // std::hashが特殊化されていれば利用する
    return std::hash<T>{}(obj);
  } else {
    // 特殊化されていなければ、各メンバのハッシュ値を再帰的に計算してXORで合成
    std::size_t result = 0;
    template for (constexpr auto m :
        std::define_static_array(std::meta::nonstatic_data_members_of(^^T,
            std::meta::access_context::unchecked()))) {
      result ^= hash_value(obj.[:m:]);
    }
    return result;
  }
}

struct Inner {
  int a;
  std::string b;
};

struct Outer {
  int x;
  Inner inner;  // ネストしたクラス型も再帰的にハッシュ化される
};

int main() {
  Outer o1{10, {1, "hello"}};
  Outer o2{10, {1, "hello"}};
  Outer o3{10, {2, "hello"}};

  std::println("hash(o1) == hash(o2): {}", hash_value(o1) == hash_value(o2));
  std::println("hash(o1) == hash(o3): {}", hash_value(o1) == hash_value(o3));
}
```
* std::hash[link /reference/functional/hash.md]
* std::convertible_to[link /reference/concepts/convertible_to.md]
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context::unchecked[link /reference/meta/access_context/unchecked.md]

#### 出力
```
hash(o1) == hash(o2): true
hash(o1) == hash(o3): false
```

### アノテーションで指定した値の範囲を検証する
アノテーションでメンバ変数に制約を付加しておくことで、メンバごとに検証コードを書くことなく、任意のクラスに対して働く汎用の検証関数を実装できる。

以下の例では、整数用の`IntRange`と浮動小数点数用の`FloatRange`を定義し、それらが付加されたメンバ変数だけを検証して、範囲外であれば[`std::out_of_range`](/reference/stdexcept/out_of_range.md)例外を送出する。アノテーションが付いていないメンバ変数は検証の対象にならない。

```cpp example
#include <meta>
#include <cstdio>
#include <format>
#include <print>
#include <stdexcept>
#include <string_view>

// 値の範囲を表すアノテーションクラス
struct IntRange {
  int min_value;
  int max_value;
};

struct FloatRange {
  double min_value;
  double max_value;
};

struct Config {
  [[=IntRange{1, 65535}]] int port;
  [[=IntRange{1, 300}]] int timeout_seconds;
  [[=FloatRange{0.0, 1.0}]] double sampling_rate;
  int retry_count;  // アノテーションがないメンバ変数は検証しない
};

// IntRangeとFloatRangeのどちらにも使える検証処理
template <class R, class T>
void check_range(std::string_view name, T value, R range) {
  if (value < range.min_value || range.max_value < value) {
    throw std::out_of_range{
      std::format("{}: {}は{}以上{}以下でなければならない",
                  name,
                  value,
                  range.min_value,
                  range.max_value)};
  }
}

// 範囲のアノテーションが付加されたメンバ変数の値を検証する
template <class T>
void validate(const T& obj) {
  template for (constexpr auto m :
      std::define_static_array(std::meta::nonstatic_data_members_of(^^T,
          std::meta::access_context::unchecked()))) {
    static constexpr auto int_annotations = std::define_static_array(
      std::meta::annotations_of_with_type(m, ^^IntRange));
    static constexpr auto float_annotations = std::define_static_array(
      std::meta::annotations_of_with_type(m, ^^FloatRange));

    // アノテーションは値のリフレクションではないため、
    // constant_of()で値を取り出してからスプライスする
    if constexpr (int_annotations.size() > 0) {
      check_range(std::meta::identifier_of(m), obj.[:m:],
                  [:std::meta::constant_of(int_annotations[0]):]);
    }
    else if constexpr (float_annotations.size() > 0) {
      check_range(std::meta::identifier_of(m), obj.[:m:],
                  [:std::meta::constant_of(float_annotations[0]):]);
    }
  }
}

int main() {
  // すべて範囲内なので、例外は送出されない
  validate(Config{
    .port = 8080,
    .timeout_seconds = 30,
    .sampling_rate = 0.5,
    .retry_count = 3
  });

  try {
    // portが範囲外
    validate(Config{
      .port = 0,
      .timeout_seconds = 30,
      .sampling_rate = 0.5,
      .retry_count = 3
    });
  } catch (const std::out_of_range& e) {
    std::println(stderr, "{}", e.what());
  }

  try {
    // sampling_rateが範囲外
    validate(Config{
      .port = 8080,
      .timeout_seconds = 30,
      .sampling_rate = 1.5,
      .retry_count = 3
    });
  } catch (const std::out_of_range& e) {
    std::println(stderr, "{}", e.what());
  }
}
```
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context::unchecked[link /reference/meta/access_context/unchecked.md]
* std::meta::annotations_of_with_type[link /reference/meta/annotations_of_with_type.md]
* std::meta::constant_of[link /reference/meta/constant_of.md]
* std::meta::identifier_of[link /reference/meta/identifier_of.md]
* std::format[link /reference/format/format.md]
* std::out_of_range[link /reference/stdexcept/out_of_range.md]
* stderr[link /reference/cstdio/stderr.md]

#### 出力
```
port: 0は1以上65535以下でなければならない
sampling_rate: 1.5は0以上1以下でなければならない
```


### アノテーションからコマンドラインオプションを解析する
アノテーションはメンバ変数の検証だけでなく、宣言からコードを生成する用途にも使える。以下の例では、Rustの[clap](https://docs.rs/clap/)のように、コマンドラインオプションの短縮名と説明をアノテーションでメンバ変数に付加し、そこからヘルプメッセージの生成と引数の解析の両方を行う。

オプションを追加したいときは`Args`にメンバ変数とアノテーションを足すだけでよく、ヘルプメッセージと解析処理のどちらにも手を入れる必要がない。

```cpp example
#include <meta>
#include <format>
#include <print>
#include <stdexcept>
#include <string>
#include <string_view>

// オプションの短縮名を表すアノテーション
struct Short {
  char name;
};

// オプションの説明を表すアノテーション
struct Help {
  const char* text;
};

struct Args {
  [[=Short{'n'}, =Help{std::define_static_string("挨拶する相手の名前")}]]
  std::string name;

  [[=Short{'c'}, =Help{std::define_static_string("挨拶を繰り返す回数")}]]
  int count = 1;
};

void assign(std::string& member, std::string_view value) {
  member = value;
}

void assign(int& member, std::string_view value) {
  member = std::stoi(std::string{value});
}

// アノテーションからヘルプメッセージを生成する
template <class T>
void print_help() {
  std::println("オプション:");
  template for (constexpr auto m :
      std::define_static_array(std::meta::nonstatic_data_members_of(^^T,
          std::meta::access_context::unchecked()))) {
    static constexpr auto shorts = std::define_static_array(
      std::meta::annotations_of_with_type(m, ^^Short));
    static constexpr auto helps = std::define_static_array(
      std::meta::annotations_of_with_type(m, ^^Help));

    std::println("  -{}, --{:<8} {}",
                 [:std::meta::constant_of(shorts[0]):].name,
                 std::meta::identifier_of(m),
                 [:std::meta::constant_of(helps[0]):].text);
  }
}

// アノテーションをもとにコマンドライン引数を解析する
template <class T>
T parse(int argc, const char* const* argv) {
  T args{};
  for (int i = 1; i < argc; ++i) {
    std::string_view arg = argv[i];
    bool matched = false;

    template for (constexpr auto m :
        std::define_static_array(std::meta::nonstatic_data_members_of(^^T,
            std::meta::access_context::unchecked()))) {
      static constexpr auto shorts = std::define_static_array(
        std::meta::annotations_of_with_type(m, ^^Short));
      constexpr std::string_view long_name = std::meta::identifier_of(m);
      constexpr char short_name = [:std::meta::constant_of(shorts[0]):].name;

      bool is_long = arg.starts_with("--") && arg.substr(2) == long_name;
      bool is_short = arg.size() == 2 && arg[0] == '-' && arg[1] == short_name;

      if (is_long || is_short) {
        if (++i == argc) {
          throw std::invalid_argument{std::format("{}: 値が指定されていない", arg)};
        }
        assign(args.[:m:], argv[i]);
        matched = true;
        break;
      }
    }

    if (!matched) {
      throw std::invalid_argument{std::format("{}: 不明なオプション", arg)};
    }
  }
  return args;
}

int main() {
  print_help<Args>();

  // コマンドライン引数を模したデータ
  const char* argv[] = {"greet", "--name", "wg21", "-c", "3"};
  Args args = parse<Args>(5, argv);

  for (int i = 0; i < args.count; ++i) {
    std::println("Hello {}", args.name);
  }
}
```
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context::unchecked[link /reference/meta/access_context/unchecked.md]
* std::meta::annotations_of_with_type[link /reference/meta/annotations_of_with_type.md]
* std::meta::constant_of[link /reference/meta/constant_of.md]
* std::meta::identifier_of[link /reference/meta/identifier_of.md]
* std::format[link /reference/format/format.md]
* std::stoi[link /reference/string/stoi.md]
* std::invalid_argument[link /reference/stdexcept/invalid_argument.md]
* starts_with[link /reference/string_view/basic_string_view/starts_with.md]

#### 出力
```
オプション:
  -n, --name     挨拶する相手の名前
  -c, --count    挨拶を繰り返す回数
Hello wg21
Hello wg21
Hello wg21
```


### JSONにシリアライズする
リフレクションでメンバ変数を走査すれば、クラスごとにシリアライズ関数を書かなくてもJSONへ変換できる。さらにアノテーションを併用することで、JSON上の表現だけをクラスの定義から制御できる。

以下の例では、キー名を変更する`Rename`と、シリアライズの対象から外す`Skip`を定義する。どちらもC++のコード上での使い方には影響せず、JSONへの変換方法だけを指定する。

```cpp example
#include <meta>
#include <concepts>
#include <format>
#include <print>
#include <string>
#include <string_view>

// JSONのキー名を変更するアノテーション
struct Rename {
  const char* name;
};

// シリアライズの対象から外すアノテーション
struct Skip {};

struct Address {
  std::string city;
  int postal_code;
};

struct Person {
  [[=Rename{std::define_static_string("first name")}]] std::string first;
  [[=Rename{std::define_static_string("last name")}]] std::string last;
  int age;
  Address address;                    // ネストしたクラスも再帰的に変換される
  [[=Skip{}]] std::string password;   // シリアライズしない
};

template <class T>
std::string to_json(const T& value) {
  if constexpr (std::integral<T> || std::floating_point<T>) {
    return std::format("{}", value);
  }
  else if constexpr (std::convertible_to<T, std::string_view>) {
    return std::format("\"{}\"", value);
  }
  else {
    std::string result = "{";
    bool is_first = true;

    template for (constexpr auto m :
        std::define_static_array(std::meta::nonstatic_data_members_of(^^T,
            std::meta::access_context::unchecked()))) {
      static constexpr auto skips = std::define_static_array(
        std::meta::annotations_of_with_type(m, ^^Skip));

      if constexpr (skips.size() == 0) {
        static constexpr auto renames = std::define_static_array(
          std::meta::annotations_of_with_type(m, ^^Rename));

        // Renameアノテーションがあればその名前を、なければメンバ変数名をキーにする
        constexpr std::string_view key = [] {
          if constexpr (renames.size() > 0) {
            return std::string_view{[:std::meta::constant_of(renames[0]):].name};
          }
          else {
            return std::meta::identifier_of(m);
          }
        }();

        if (!is_first) {
          result += ',';
        }
        is_first = false;
        result += std::format("\"{}\":{}", key, to_json(value.[:m:]));
      }
    }
    return result + '}';
  }
}

int main() {
  Person person{
    .first = "Taro",
    .last = "Yamada",
    .age = 30,
    .address = {.city = "Tokyo", .postal_code = 1000001},
    .password = "secret"
  };

  std::println("{}", to_json(person));
}
```
* std::meta::nonstatic_data_members_of[link /reference/meta/nonstatic_data_members_of.md]
* std::meta::access_context::unchecked[link /reference/meta/access_context/unchecked.md]
* std::meta::annotations_of_with_type[link /reference/meta/annotations_of_with_type.md]
* std::meta::constant_of[link /reference/meta/constant_of.md]
* std::meta::identifier_of[link /reference/meta/identifier_of.md]
* std::format[link /reference/format/format.md]
* std::integral[link /reference/concepts/integral.md]
* std::floating_point[link /reference/concepts/floating_point.md]
* std::convertible_to[link /reference/concepts/convertible_to.md]

#### 出力
```
{"first name":"Taro","last name":"Yamada","age":30,"address":{"city":"Tokyo","postal_code":1000001}}
```


## <a id="relative-page" href="#relative-page">関連項目</a>
- [`<meta>`ヘッダ](/reference/meta.md)
- [C++26 コンパイル時のタプルやリストを展開処理する`template for`文](/lang/cpp26/expansion_statements.md)
- [C++29 consteval-only型の規則をconsteval-only値の規則へ置き換え](/lang/cpp29/consteval-only_values.md)
- [C++26 定数評価での例外送出を許可](/lang/cpp26/allowing_exception_throwing_in_constant-evaluation.md)
- [C++26 標準ライブラリの型を構造的型として指定できるようにする](/lang/cpp26/pragmatic_approach_to_standard_structural_types.md)


## 参照
- [P2996R13 Reflection for C++26](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html)
    - C++26での静的リフレクションの基本機能。リフレクション演算子`^^`、スプライス演算子`[: :]`、`std::meta::info`型、`<meta>`ヘッダのメタ関数群を導入する。
- [P3394R4 Annotations for Reflection](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3394r4.html)
    - 宣言にコンパイル時定数を付加するアノテーション機能`[[=expr]]`と、それを取得するための`annotations_of()`メタ関数を追加する。
- [P3293R3 Splicing a base class subobject](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3293r3.html)
    - 基底クラスのリフレクションに対するメンバアクセスのスプライス`obj.[:base:]`と、基底クラスとメンバ変数を統合取得する`subobjects_of()`を追加する。
- [P3096R12 Function Parameter Reflection in Reflection for C++26](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3096r12.pdf)
    - 関数パラメータのリフレクションを追加する。`parameters_of()`、`return_type_of()`、`has_default_argument()`などのメタ関数を導入する。
- [P3491R3 `define_static_{string,object,array}`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3491r3.html)
    - コンパイル時に計算した値を静的ストレージに配置するための`define_static_string()`、`define_static_array()`、`define_static_object()`を追加する。
- [P3560R2 Error Handling in Reflection](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3560r2.html)
    - リフレクションのメタ関数のエラー処理として`std::meta::exception`例外クラスを導入する。コンパイル時例外として動作する。
- [P3598R0 CWG 3158 — `const`-ification of Splice Expressions](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3598r0.pdf)
    - 変数のリフレクションに対するスプライス式に対して、対応する*id-expression*と同様の文脈依存な型調整（`const`化など）を適用するよう仕様を修正する。
- [P4466R2 Selectively transparent `using-declarator`s (response to FI-067)](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4466r2.html)
    - C++26で、`using`宣言がそれ自身の名前空間スコープへ宣言を引き上げている場合に限り、その名前へ`^^`を適用できるようになった。
