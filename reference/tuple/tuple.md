# tuple
* tuple[meta header]
* std[meta namespace]
* class template[meta id-type]
* cpp11[meta cpp]

```cpp
namespace std {
  template <class... Args>
  class tuple;
}
```

## 概要
`tuple`型は、複数の型の値を保持する「タプル」を表現するためのクラスである。

[`pair`](/reference/utility/pair.md)型は2つの型の値を保持する「組」を表現することができるが、`tuple`ではN個の型の値を扱うことができる。


## 備考
- C++17 : すべての要素型がトリビアルに破棄可能（`(`[`is_trivially_destructible_v`](/reference/type_traits/is_trivially_destructible.md)`<Types> && ...)`が`true`）である場合、`tuple`のデストラクタもトリビアルなデストラクタとなる
    - これにより`tuple`はリテラル型となり、定数式で使用できる
- C++26 : `Types`のすべての型が[構造的型](/lang/cpp20/class_types_in_non-type_template_parameters.md)である場合、`tuple`も構造的型として指定され、定数テンプレートパラメータとして使用できる。2つの値`x`と`y`は、すべての`I`について以下のいずれかが成り立つ場合に限り、テンプレート引数として同値となる
    - `Types...[I]`が参照型であり、[`get<I>(x)`](tuple/get.md)と[`get<I>(y)`](tuple/get.md)が同一のオブジェクトもしくは関数を指す
    - そうでなく、[`get<I>(x)`](tuple/get.md)と[`get<I>(y)`](tuple/get.md)が参照するオブジェクトがテンプレート引数として同値である


## メンバ関数

| 名前 | 説明 | 対応バージョン |
|-------------------------------------|-------------------------------------------|-------|
| [`(constructor)`](tuple/op_constructor.md) | コンストラクタ | C++11 |
| [`operator=`](tuple/op_assign.md) | 代入演算子 | C++11 |
| [`swap`](tuple/swap.md)           | 異なる`tuple`オブジェクトと値を入れ替える | C++11 |


## 非メンバ関数
### タプル生成関数

| 名前 | 説明 | 対応バージョン |
|---------------------------------------------------|---------------------------------------------------|-------|
| [`ignore`](ignore.md)                     | 無視する要素のプレースホルダー(constant variable) | C++11 |
| [`make_tuple`](make_tuple.md)             | 引数のコピーからタプルを生成する | C++11 |
| [`forward_as_tuple`](forward_as_tuple.md) | 引数の完全な型からタプルを生成する | C++11 |
| [`tie`](tie.md)                           | 引数への参照からタプルを生成する | C++11 |
| [`tuple_cat`](tuple_cat.md)               | 複数のタプルから1つのタプルを生成する | C++11 |


### 要素アクセス

| 名前 | 説明 | 対応バージョン |
|-------------------------|----------------------------------|-------|
| [`get`](tuple/get.md) | `tuple`の`i`番目の要素を参照する | C++11 |


### 入れ替え

| 名前 | 説明 | 対応バージョン |
|--------------------------------|--------------------------------------|-------|
| [`swap`](tuple/swap_free.md) | 2つの`tuple`オブジェクトを入れ替える | C++11 |


### 比較演算子

| 名前 | 説明 | 対応バージョン |
|-------------------------------------------|------------------------------------|-------|
| [`operator==`](tuple/op_equal.md)         | 等値比較を行う | C++11 |
| [`operator!=`](tuple/op_not_equal.md)     | 非等値比較を行う | C++11 |
| [`operator<=>`](tuple/op_compare_3way.md) | 三方比較を行う | C++20 |
| [`operator<`](tuple/op_less.md)           | 左辺が右辺よりも小さいか比較を行う | C++11 |
| [`operator<=`](tuple/op_less_equal.md)    | 左辺が右辺以下か比較を行う | C++11 |
| [`operator>`](tuple/op_greater.md)        | 左辺が右辺より大きいか比較を行う | C++11 |
| [`operator>=`](tuple/op_greater_equal.md) | 左辺が右辺以上か比較を行う | C++11 |


## 推論補助

| 名前 | 説明 | 対応バージョン |
|---------------------------------------------|------------------------------------|-------|
| [`(deduction_guide)`](tuple/op_deduction_guide.md) | クラステンプレートの推論補助 | C++17 |


## tuple-like とのユーティリティ
| 名前                                                        | 説明                                                                   | 対応バージョン |
|-------------------------------------------------------------|----------------------------------------------------------------------|-----------|
| [`operator==`](tuple/op_equal.md)                           | [`tuple-like`](tuple-like.md)なオブジェクトとの等値比較を行う                     | C++23     |
| [`operator<=>`](tuple/op_compare_3way.md)                   | [`tuple-like`](tuple-like.md)なオブジェクトとの三方比較を行う                     | C++23     |
| [`common_type`](tuple/common_type.md)                       | [`tuple-like`](tuple-like.md)なオブジェクトとの共通型を取得できるようにする特殊化        | C++23     |
| [`basic_common_reference`](tuple/basic_common_reference.md) | [`tuple-like`](tuple-like.md)なオブジェクトとの共通の参照型を取得出来るようにする特殊化 | C++23     |


## 例
### 基本的な使い方 (C++11)
```cpp example
#include <iostream>
#include <tuple>
#include <string>

int main()
{
  // 3要素のタプルを作る
  std::tuple<int, char, std::string> t = std::make_tuple(1, 'a', "hello");

  // 0番目の要素を参照
  int& i = std::get<0>(t);
  std::cout << i << std::endl;

  // 2番目の要素を参照
  std::string& s = std::get<2>(t);
  std::cout << s << std::endl;
}
```
* std::get[link tuple/get.md]
* std::make_tuple[link make_tuple.md]

#### 出力
```
1
hello
```


### 基本的な使い方 (C++17)
```cpp example
#include <iostream>
#include <tuple>
#include <string>

// 関数から複数の値を返す
std::tuple<int, char, std::string> f()
{
  // std::make_tuple()はほとんどの状況で必要ない
  return {1, 'a', "hello"};
}

int main()
{
  // 構造化束縛でタプルを分解して、それぞれの要素を代入
  auto [a, b, c] = f();

  std::cout << a << std::endl;
  std::cout << b << std::endl;
  std::cout << c << std::endl;
}
```
* std::make_tuple[link make_tuple.md]

#### 出力
```
1
a
hello
```


### プロキシ参照としての使い方（C++23）
C++23 で[`zip_view`](/reference/ranges/zip_view.md)などが追加されたことに伴い、すべての要素がプロキシ参照であるような`tuple`は[プロキシ参照](/reference/iterator/indirectly_writable.md)として使用することが出来るようになった。

```cpp example
#include <iostream>
#include <tuple>
#include <string_view>
#include <format>
#include <utility>

struct A
{
	A(int i, double d)
		: i(i)
		, d(d)
	{}

	std::tuple<int&, double&> f()
	{
		// this が A* なので
		// i: int
		// d: double
		// ということと同じ
		return {i, d};
	}

	std::tuple<const int&, const double&> f() const
	{
		// this が const A* なので
		// i: const int
		// d: const double
		// ということと同じ
		return {i, d};
	}

private:
	int    i;
	double d;
};

int main()
{
	// プロキシ参照である tuple の性質
	{
		A a{0, 0.0};

		// std::tuple<int&, double&>
		/***/ auto /***/ proxy = a.f();

		// const std::tuple<int&, double&>
		const auto const_proxy = a.f();

		// std::tuple<const int&, const double&>
		/***/ auto /***/ proxy_to_const = std::as_const(a).f();

		// const std::tuple<const int&, const double&>
		const auto const_proxy_to_const = std::as_const(a).f();

		// OK（各要素が指すオブジェクトの値について、代入操作がなされる）
		proxy       = a.f();
		const_proxy = a.f();

		// NG（各要素が指すオブジェクトを変更できない！）
		// proxy_to_const       = a.f();
		// const_proxy_to_const = a.f();
	}

	// 使い方
	{
		auto print = [](std::string_view prefix, A& a) {

			// 構造化束縛で分解
			// i: int&
			// d: double&
			auto [i, d] = a.f();

			std::cout << std::format("{}: i={}, d={}\n", prefix, i, d);
		};

		A a{0, 0.0}, b{1, 1.0};

		print("before a", a);
		print("before b", b);

		// プロキシ参照として使える tuple 同士の swap 操作で
		// 問題なく各要素が指す先のオブジェクトについて swap 操作が行える
		std::ranges::swap(a.f(), b.f());

		print("after  a", a);
		print("after  b", b);
	}
}
```

#### 出力
```
before a: i=0, d=0
before b: i=1, d=1
after  a: i=1, d=1
after  b: i=0, d=0
```

### 定数テンプレートパラメータとして使用する (C++26)
```cpp example
#include <print>
#include <tuple>

template <std::tuple<int, char> Config>
struct Printer {
  static void print() {
    std::println("{} {}", std::get<0>(Config), std::get<1>(Config));
  }
};

int main() {
  Printer<{3, 'a'}>::print();
}
```
* std::get[link tuple/get.md]

#### 出力
```
3 a
```


## バージョン
### 言語
- C++11

### 処理系
- [Clang](/implementation.md#clang): 3.0 [mark verified]
- [GCC](/implementation.md#gcc): 4.3.4 [mark verified], 4.4.4 [mark verified], 4.5.2 [mark verified], 4.6.1 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2008 [mark verified], 2010 [mark verified]


## 関連項目
- [`std::pair`](/reference/utility/pair.md)
- [C++17 構造化束縛](/lang/cpp17/structured_bindings.md)
- [C++26 コンパイル時のタプルやリストを展開処理する`template for`文](/lang/cpp26/expansion_statements.md)
- [C++26 標準ライブラリの型を構造的型として指定できるようにする](/lang/cpp26/pragmatic_approach_to_standard_structural_types.md)

## 参照
- [タプル - Wikipedia](https://ja.wikipedia.org/wiki/%E3%82%BF%E3%83%97%E3%83%AB)
- [P2321R2 `zip`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2321r2.html)
- [LWG Issue 2796. `tuple` should be a literal type](https://cplusplus.github.io/LWG/issue2796)
    - C++17で、全ての要素型がトリビアルに破棄可能な場合は`tuple`のデストラクタもトリビアルになることが明記され、リテラル型として定数式で使用できることが保証された
    - この修正は欠陥報告(DR)であり、C++11以降に遡及して適用される。処理系は当初からデストラクタを宣言しておらず（暗黙定義のトリビアルなデストラクタを持つ）挙動は変わらない、規格の記載漏れの補完であるため
- [P3861R1 Pragmatic approach to standard structural types](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3861r1.pdf)
    - C++26で、要素型がすべて構造的型である場合にこのクラスも構造的型として指定され、定数テンプレートパラメータとして使用できるようになった
