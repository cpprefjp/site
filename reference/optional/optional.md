# optional
* optional[meta header]
* std[meta namespace]
* class template[meta id-type]
* cpp17[meta cpp]

```cpp
namespace std {
  template <class T>
  class optional;

  // 参照に対する部分特殊化 (C++26)
  template <class T>
  class optional<T&>;


  // viewコンセプトを有効化する (C++26)
  template<class T>
  constexpr bool ranges::enable_view<optional<T>> = true;

  // std::formatによるフォーマットを無効化する (C++26)
  template<class T>
  constexpr auto format_kind<optional<T>> = range_format::disabled;

  // borrowed_rangeコンセプトを有効化する (C++26)
  template<class T>
  constexpr bool ranges::enable_borrowed_range<optional<T&>> = true;
}
```

## 概要
`optional`クラスは、任意の型`T`の値を有効値として、あらゆる型に共通の無効値状態を表現できる型である。

このクラスには、大きく2つの用途がある：

1. オブジェクトの初期化タイミングを遅延させる
2. エラー報告のために、あらゆる型に共通の無効値表現を持たせる

オブジェクトは定義した時点で初期化が行われるが、`optional`クラスはその初期化タイミングを遅延させるために使用できる。この用途には、[`std::shared_ptr`](/reference/memory/shared_ptr.md)のようなスマートポインタを使用することもできるが、このクラスは動的メモリ確保を行わないため、リソース管理ではなく初期化タイミングを遅延させるだけであれば、このクラスの方が適している。

エラー報告について、このクラスを使用しない場合、従来の方法として有効値と無効値は、以下のように表現されていた：

- `int`型の場合、0以上の値を有効な値とし、エラーが起きたら負数を代入する
- ポインタの場合、オブジェクトへのポインタを有効な値とし、どこも指さないヌルポインタを無効値として代入する

このような有効値と無効値の表現は、変数単位もしくはAPI・ライブラリ単位での仕様である。`optional`クラスでは、[`nullopt`](nullopt_t.md)という特殊な定数を無効値とし、あらゆる型に共通の無効状態を持たせられるようになっている。

このクラスは、ヒープからの動的メモリ確保を行わない。実装は配置newや[`std::aligned_storage`](/reference/type_traits/aligned_storage.md)のような機能によって、スタック領域のメモリのみを使用する。


## テンプレートパラメータ制約
プライマリテンプレート`optional<T>`の型`T`が以下のいずれかに該当してはならない：

- 参照型
- (CV修飾された)[`std::in_place_t`](/reference/utility/in_place_t.md)
- (CV修飾された)[`std::nullopt_t`](nullopt_t.md)

また、型`T`は[`std::destructible`](/reference/concepts/destructible.md)要件を満たすこと。


## 参照に対する部分特殊化 (C++26)
このクラスは、`optional<T&>`のように参照を保持できる。内部的には`T`へのポインタとして保持され、代入時には参照先を再束縛 (rebind) する。

`optional<T&>`は以下の特徴をもつ：

- ダングリング参照を防ぐため、一時オブジェクトから構築するオーバーロードは削除定義される
- 代入は参照先の再束縛 (rebind) を行う（参照先オブジェクトへの代入ではない）
- [`emplace()`](optional/emplace.md)は参照先の再束縛を行う意味論であるため、可変長引数版や[`std::initializer_list`](/reference/initializer_list/initializer_list.md)版はなく、単一引数のみ受け取る
- `optional<T&>`はトリビアルコピー可能 (trivially copyable) である
- モナド操作 ([`and_then()`](optional/and_then.md), [`transform()`](optional/transform.md), [`or_else()`](optional/or_else.md)) も使用可能
- イテレータ ([`begin()`](optional/begin.md)/[`end()`](optional/end.md)) およびメンバ型`iterator`/`const_iterator`は、`T`が未知境界の配列 (`T[]`のような型) でないオブジェクト型である場合にのみ提供される。`T`が関数型や不完全な配列型のときにイテレータの戻り値型が不正となる問題を避けるためである


## 備考
- このクラスの前身となった[Boost Optional Library](https://boost.org/libs/optional)では、`optional<int&>`のように左辺値参照を要素型とした場合に、無効値の領域を最適化する機能が入っていた。
- C++26 : `T`が[構造的型](/lang/cpp20/class_types_in_non-type_template_parameters.md)である場合、`optional<T>`も構造的型として指定され、定数テンプレートパラメータとして使用できる。2つの値`x`と`y`は、以下のいずれかが成り立つ場合に限り、テンプレート引数として同値となる
    - `x.`[`has_value()`](optional/has_value.md)と`y.`[`has_value()`](optional/has_value.md)がともに`false`である
    - ともに`true`であり、保持している値がテンプレート引数として同値である
- C++26 : `optional<T&>`も構造的型として指定される。2つの値`x`と`y`は、以下のいずれかが成り立つ場合に限り、テンプレート引数として同値となる
    - `x.`[`has_value()`](optional/has_value.md)と`y.`[`has_value()`](optional/has_value.md)がともに`false`である
    - ともに`true`であり、`*x`と`*y`が同一のオブジェクトもしくは関数を指す


## メンバ関数
### 構築・破棄

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`(constructor)`](optional/op_constructor.md) | コンストラクタ | C++17 |
| [`(destructor)`](optional/op_destructor.md)   | デストラクタ | C++17 |


### 代入

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`operator=`](optional/op_assign.md) | 代入演算子 | C++17 |
| [`emplace`](optional/emplace.md)     | 要素型のコンストラクタ引数から直接構築する | C++17 |
| [`swap`](optional/swap.md)           | 他の`optional`オブジェクトとデータを入れ替える | C++17 |
| [`reset`](optional/reset.md)         | 有効値を保持していない状態にする | C++17 |


### イテレータ

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`begin`](optional/begin.md) | `optional`をrangeとした時の先頭要素を指すイテレータを取得する | C++26 |
| [`end`](optional/end.md) | `optional`をrangeとした時の末尾要素の次を指すイテレータを取得する | C++26 |


### 値の観測

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`operator*`](optional/op_deref.md)    | 間接参照 | C++17 |
| [`operator->`](optional/op_arrow.md)   | メンバアクセス | C++17 |
| [`operator bool`](optional/op_bool.md) | 有効な値を保持しているかを判定する | C++17 |
| [`has_value`](optional/has_value.md)   | 有効な値を保持しているかを判定する | C++17 |
| [`value`](optional/value.md)           | 有効値を取得する | C++17 |
| [`value_or`](optional/value_or.md)     | 有効値もしくは指定された無効値を取得する | C++17 |
| [`get_ptr`](optional/get_ptr.md)       | 有効値へのポインタを取得する | C++29 |


### モナド操作

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`and_then`](optional/and_then.md)   | 有効値に対して関数を適用する | C++23 |
| [`transform`](optional/transform.md) | 有効値を変換する | C++23 |
| [`or_else`](optional/or_else.md)     | 無効値に対して関数を適用する | C++23 |


## メンバ型

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| `value_type` | 要素型`T` | C++17 |
| `iterator` | 実装定義のイテレータ型。[`contiguous_iterator`](/reference/iterator/contiguous_iterator.md)、[`random_access_iterator`](/reference/iterator/random_access_iterator.md)、constexprイテレータのモデルであり、コンテナのイテレータに対するすべての要件を満たす | C++26 |
| `const_iterator` | 実装定義の読み取り専用イテレータ型。[`contiguous_iterator`](/reference/iterator/contiguous_iterator.md)、[`random_access_iterator`](/reference/iterator/random_access_iterator.md)、constexprイテレータのモデルであり、コンテナのイテレータに対するすべての要件を満たす | C++26 |


## 非メンバ関数
### ヘルパ関数

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`make_optional`](make_optional.md) | 有効な値を保持する`optional`オブジェクトを構築する | C++17 |


### 値の入れ替え

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`swap`](optional/swap_free.md) | 2つの`optional`オブジェクトを入れ替える | C++17 |


### 比較演算子

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`operator==`](optional/op_equal.md)         | 等値比較 | C++17 |
| [`operator!=`](optional/op_not_equal.md)     | 非等値比較 | C++17 |
| [`operator<=>`](optional/op_compare_3way.md) | 三方比較 | C++20 |
| [`operator<`](optional/op_less.md)           | 左辺が右辺より小さいかを判定する | C++17 |
| [`operator<=`](optional/op_less_equal.md)    | 左辺が右辺以下かを判定する | C++17 |
| [`operator>`](optional/op_greater.md)        | 左辺が右辺より大きいかを判定する | C++17 |
| [`operator>=`](optional/op_greater_equal.md) | 左辺が右辺以上かを判定する | C++17 |


## 推論補助

| 名前 | 説明 | 対応バージョン |
|---------------------------------------------|------------------------------------|-------|
| [`(deduction_guide)`](optional/op_deduction_guide.md) | クラステンプレートの推論補助 | C++17 |


## ハッシュサポート

| 名前 | 説明 | 対応バージョン |
|------------------------------------------------|----------------------------------------|-------|
| `template <class T> struct hash;`              | `hash`クラスの先行宣言                 | C++17 |
| `template <class T> struct hash<optional<T>>;` | `hash`クラスの`optional`に対する特殊化 | C++17 |


## 例
```cpp example
#include <iostream>
#include <optional>

// 除算をする関数。
// ゼロ割りを試みた場合、無効値が返る
std::optional<int> safe_divide(int a, int b)
{
  if (b == 0)
    return std::nullopt;

  return a / b;
}

int main()
{
  // 9/3を計算する
  std::optional<int> result1 = safe_divide(9, 3);
  if (result1) { // 計算に成功した場合、有効値が返る
    int x = result1.value(); // 有効値を取り出す
    std::cout << x << std::endl;
  }

  // 3/0の計算を試みる
  std::optional<int> result2 = safe_divide(3, 0);
  if (!result2) { // 計算に失敗した場合、無効値が返る
    std::cout << "error" << std::endl;
  }
}
```
* std::nullopt[link nullopt_t.md]
* if (result1)[link optional/op_bool.md]
* if (!result2)[link optional/op_bool.md]
* result1.value()[link optional/value.md]

### 出力
```
3
error
```


### 参照型を保持する例 (C++26)
```cpp example
#include <print>
#include <optional>
#include <map>
#include <string>

// コンテナからの要素検索。見つからない場合は無効値を返す
std::optional<const std::string&>
  find_value(const std::map<int, std::string>& m, int key)
{
  auto it = m.find(key);
  if (it != m.end()) {
    return it->second;  // 要素への参照を返す (コピーは発生しない)
  }
  return std::nullopt;
}

int main()
{
  std::map<int, std::string> m = {
    {1, "Alice"},
    {2, "Bob"},
    {3, "Charlie"}
  };

  // 値が見つかった場合
  if (auto name = find_value(m, 2)) {
    // コピーではなく参照を保持しているため、効率的にアクセスできる
    std::println("{}", name.value());
  }

  // 値が見つからなかった場合
  if (auto name = find_value(m, 99); !name) {
    std::println("not found");
  }

  // モナド操作との組み合わせ
  auto result = find_value(m, 1)
    .transform([](const std::string& s) { return s.size(); })
    .value_or(0u);
  std::println("{}", result);
}
```
* std::nullopt[link nullopt_t.md]
* std::println[link /reference/print/println.md]
* name.value()[link optional/value.md]
* .transform[link optional/transform.md]
* .value_or[link optional/value_or.md]

#### 出力
```
Bob
not found
5
```


### 定数テンプレートパラメータとして使用する (C++26)
```cpp example
#include <print>
#include <optional>

template <std::optional<int> Limit>
struct Buffer {
  static void print() {
    if (Limit) {
      std::println("limit={}", Limit.value());
    }
    else {
      std::println("unlimited");
    }
  }
};

int main() {
  Buffer<{256}>::print();
  Buffer<{}>::print();
}
```

#### 出力
```
limit=256
unlimited
```


## バージョン
### 言語
- C++17

### 処理系
- [Clang](/implementation.md#clang): 4.0.1 [mark verified]
- [GCC](/implementation.md#gcc): 7.2 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): ??


## 関連項目
- [C++26 標準ライブラリの型を構造的型として指定できるようにする](/lang/cpp26/pragmatic_approach_to_standard_structural_types.md)


## 参照
- [N1878 A proposal to add an utility class to represent optional objects (Revision 1)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2005/n1878.htm)
- [N3406 A proposal to add a utility class to represent optional objects (Revision 2)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2012/n3406.html)
- [N3527 A proposal to add a utility class to represent optional objects (Revision 3)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3527.html)
- [N3672 A proposal to add a utility class to represent optional objects (Revision 4)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3672.html)
- [N3793 A proposal to add a utility class to represent optional objects (Revision 5)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3793.html)
- [N3966 Fixes for optional objects](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3966.html)
- [N3982 Rvalue reference overloads for optional](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3982.html)
- [N4480 Programming Languages — C++ Extensions for Library Fundamentals](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/n4480.html)
- [P0220R0 Adopt Library Fundamentals TS for C++17](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r0.html)
- [P0220R1 Adopt Library Fundamentals V1 TS Components for C++17 (R1)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0220r1.html)
- [P0032R0 Homogeneous interface for `variant`, `any` and `optional`](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0032r0.pdf)
- [P0032R1 Homogeneous interface for `variant`, `any` and `optional` (Revision 1)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2015/p0032r1.pdf)
- [P0032R2 Homogeneous interface for `variant`, `any` and `optional` (Revision 2)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0032r2.pdf)
- [P0032R3 Homogeneous interface for `variant`, `any` and `optional` (Revision 3)](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0032r3.pdf)
- [P0307R0 Making Optional Greater Equal Again](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0307r0.pdf)
- [P0307R2 Making Optional Greater Equal Again](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0307r2.pdf)
- [P0504R0 Revisiting in-place tag types for `any`/`optional`/`variant`](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2016/p0504r0.html)
- [LWG Issue 3196. `std::optional<T>` is ill-formed is `T` is an array](https://wg21.cmeerw.net/lwg/issue3196)
- [P0798R8 Monadic operations for std::optional](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p0798r8.html)
- [P2988R12 `std::optional<T&>`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2988r12.pdf)
    - C++26で参照型`T&`に対する部分特殊化を追加
- [P4189R0 `get()`ing the pointer from `optional`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4189r0.html)
    - C++29で、有効値へのポインタを取得する[`get_ptr()`](optional/get_ptr.md)メンバ関数が追加された
- [P3836R2 `optional<T&>` Should Be Trivially Copyable](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3836r2.html)
    - C++26で`optional<T&>`がトリビアルコピー可能であることを保証
- [LWG Issue 4308. `std::optional<T&>::iterator` can't be a contiguous iterator for some `T`](https://cplusplus.github.io/LWG/issue4308)
    - C++26で、`optional<T&>`のイテレータ／メンバ型`iterator`が、`T`が未知境界の配列でないオブジェクト型である場合にのみ提供されるよう制限された
- [P3861R1 Pragmatic approach to standard structural types](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3861r1.pdf)
    - C++26で、`T`が構造的型である場合にこのクラスも構造的型として指定され、定数テンプレートパラメータとして使用できるようになった
