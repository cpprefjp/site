# enforced
* contracts[meta header]
* std::contracts::controls[meta namespace]
* variable[meta id-type]
* cpp26[meta cpp]

```cpp
namespace std::contracts::controls {
  inline constexpr /*unspecified*/ enforced = /*unspecified*/;
}
```

## 概要
`enforced`は、契約アサーションを必ずチェックさせるためのラベルである。

契約アサーション導入子 (`pre`、`post`、`contract_assert`) のあとに`<`と`>`で囲んで指定すると、コンパイルオプションで契約チェックを無効 (`ignore`) にした翻訳単位でも、その契約アサーションはチェックされる。違反した場合、プログラムは終了する。`observe`を指定した場合も、違反を報告したあとに処理が継続することはない。

評価セマンティクスの用語でいうと、ラベルを指定した契約アサーションは[終了セマンティクス](/lang/cpp26/contracts.md) (`enforce`または`quick-enforce`) のいずれかで評価される。どちらが選ばれるかは処理系定義である。

チェックを外せないことを、関数を宣言する側で保証できる点がこのラベルの目的である。バッファの境界チェックや権限の確認のように、すり抜けられるとセキュリティ上の問題になる条件に指定する。このような条件は、ライブラリの利用者がビルド設定で契約チェックを無効にしたとしても、チェックを残しておく必要がある。

一方、すべての契約アサーションにこのラベルを付けるべきではない。チェックのコストを払えない場面で無効化できることは契約プログラミングの利点であり、ラベルを付けた契約アサーションはその選択肢を奪う。

```cpp
#include <contracts>

int f(int x)
  pre<std::contracts::controls::enforced>(x > 0)
{
  return x;
}
```

この変数の型は未規定であり、値を読み取る用途はない。ラベルとして指定するためだけに存在する。


## 備考
- ラベル名は通常の名前探索で解決されるため、使用するには[`<contracts>`](/reference/contracts.md)ヘッダのインクルードが必要である
- 完全修飾名は長いため、`using`宣言 (`using std::contracts::controls::enforced;`)、名前空間の別名 (`namespace ctl = std::contracts::controls;`)、`using`指令 (`using namespace std::contracts::controls;`) のいずれでも短縮できる。ヘッダでは、インクルードしたすべての翻訳単位に名前を持ち込まないよう、`using`指令を名前空間スコープで書くことは避ける。詳細は[契約プログラミング](/lang/cpp26/contracts.md)を参照
- 自分で別名の変数を用意することはできない。ラベルとして指定できるのは、この変数そのものを表す*id-expression*に限られる
- ラベルとして指定する*id-expression*は、型依存・値依存であってはならない
- 同じ関数の再宣言どうしで、ラベルを指定しているものとしていないものが混在する場合、そのプログラムは不適格となる


## 例
```cpp example
#include <contracts>
#include <iostream>

// 名前空間の別名でも指定できる
namespace scl = std::contracts::controls;

int divide(int a, int b)
  pre<scl::enforced>(b != 0)
{
  return a / b;
}

int main()
{
  std::cout << divide(6, 2) << std::endl;

  // divide(1, 0) は事前条件違反となる。
  // 翻訳単位の評価セマンティクスがignoreやobserveであっても、
  // このラベルを指定した契約アサーションの違反では処理が継続せず、
  // プログラムが終了する
}
```
* scl::enforced[color ff0000]

### 出力
```
3
```


## バージョン
### 言語
- C++26

### 処理系
- [Clang](/implementation.md#clang): 23 [mark noimpl]
- [GCC](/implementation.md#gcc): 17 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 関連項目
- [契約プログラミング](/lang/cpp26/contracts.md)
- [`std::contracts::evaluation_semantic`](../evaluation_semantic.md)
- [`std::contracts::contract_violation::is_terminating`](../contract_violation/is_terminating.md)


## 参照
- [P4451R2 Early Adoption of an Always-Enforced Label](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4451r2.pdf)
    - C++26で、このラベルが追加された
