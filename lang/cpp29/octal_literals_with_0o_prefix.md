# 8進数リテラルに0o接頭辞を追加 [P0085R5]
* cpp29[meta cpp]

<!-- start lang caution -->

このページはC++29に採用された言語機能の変更を解説しています。

のちのC++規格でさらに変更される場合があるため[関連項目](#relative-page)を参照してください。

<!-- last lang caution -->

## 概要
C++29では、8進数リテラルの接頭辞として`0o`・`0O` (ゼロ・オー) を書けるようにする。

```cpp
int x = 0o14; // 8進数の14。10進数では12
```

これは、16進数リテラルの`0x`・2進数リテラルの`0b`と同じ形式の接頭辞である。

あわせて、`0`で始まる従来の8進数リテラルを非推奨とする。ただし、`0`そのものは非推奨とならない。

```cpp
int a = 0;   // OK
int b = 042; // 非推奨。0o42と書くこと
int c = 000; // 非推奨。0と書くこと
```


## 仕様
8進数リテラルは、接頭辞をもつものともたないものに分けられる：

- *prefixed-octal-literal* : *octal-prefix* *octal-digit-sequence*
- *unprefixed-octal-literal* : `0`、もしくは`0`に続けて`'`（省略可）と*octal-digit-sequence*
- *octal-prefix* : `0o`、もしくは`0O`
- *octal-digit-sequence* : *octal-digit*を`'`（省略可）で区切って並べたもの
- *octal-digit* : `0` `1` `2` `3` `4` `5` `6` `7`

このほか、以下の規則が適用される：

- `0o`と`0O`に、機能としての違いはない
- [数値リテラルの桁区切り文字](/lang/cpp14/digit_separators.md)`'`と組み合わせて使用できる
- `0`ではない*unprefixed-octal-literal*は非推奨である

この変更により、C++29時点で規定される基数リテラルは以下のものとなる：

- 10進数リテラル（接頭辞の指定なし）
- 16進数リテラル（`0x`もしくは`0X`を接頭辞として指定する）
- 8進数リテラル（`0o`もしくは`0O`を接頭辞として指定する。接頭辞`0`を指定する形式は非推奨）
- [2進数リテラル](/lang/cpp14/binary_literals.md)（`0b`もしくは`0B`を接頭辞として指定する）

この機能を使用できるかどうかは、機能テストマクロ`__cpp_0o_octals`によって判定できる。


## 備考
- 標準ライブラリの入出力は、この接頭辞に対応しない。[`std::format()`](/reference/format/format.md)や[`std::ostream`](/reference/ostream/basic_ostream.md)が`0o`接頭辞を出力することはなく、[`std::strtol()`](/reference/cstdlib/strtol.md)や[`std::from_chars()`](/reference/charconv/from_chars.md)が`0o`接頭辞を解釈することもない。これらへの対応は将来の提案文書に委ねられている
- `01`から`07`までのリテラルは、8進数として解釈しても10進数として解釈しても同じ値となる。このため、処理系がこれらに対して非推奨の警告を出さないことを選んでもよい


## 例
```cpp example
#include <print>

int main()
{
  // 接頭辞0o・0Oで8進数リテラルを書く
  std::println("{}", 0o14);
  std::println("{}", 0O14);

  // 数値リテラルの桁区切り文字と組み合わせられる
  std::println("{}", 0o1'234);

  // 従来の0で始まる8進数リテラルは非推奨 (0そのものを除く)
  std::println("{}", 042);
  std::println("{}", 0);
}
```

### 出力
```
12
12
668
34
0
```


## この機能が必要になった背景・経緯
`0`で始まる整数リテラルを8進数として解釈する規則は、桁を揃えるために先頭へ`0`を詰める記法と見分けがつかず、誤読されやすい。たとえば以下のコードは、書き手が10進数の`100`、`42`、`107`、`0`を並べたつもりでも、`042`は10進数の`34`として解釈される。

```cpp
std::array<std::array<int, 2>, 2> table = {
  {100, 042},
  {107, 000}
};
```

このような誤りは発見しにくく、バージョン番号を0詰めで書いた箇所などで実際に不具合を引き起こしている。

そこで、`0x`・`0b`と同じ形式の接頭辞`0o`を追加し、従来の形式を非推奨とすることで、処理系が警告を出せるようにした。`o`や`q`といった英字で始める案ではなく`0o`としたのは、数値リテラルが英字から始まると変数名と紛らわしくなるためである。

この変更は、C言語で同じ接頭辞を追加したN3353に対応するものである。N3353自体が、この提案文書の初期の版をきっかけとして提出された。


## <a id="relative-page" href="#relative-page">関連項目</a>
- [C++14 2進数リテラル](/lang/cpp14/binary_literals.md)
- [C++14 数値リテラルの桁区切り文字](/lang/cpp14/digit_separators.md)


## 参照
- [P0085R5 Oo… adding a coherent character sequence to begin octal-literals](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p0085r5.html)
    - C++29で、8進数リテラルの接頭辞`0o`・`0O`が追加され、`0`で始まる従来の8進数リテラルが非推奨となった
- [WG14 N3353 Obsolete implicitly octal literals and add delimited escape sequences](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3353.htm)
    - C言語側で、`0o`・`0O`接頭辞の追加と、`0`で始まる8進数リテラルの廃止予定 (obsolescent) 化が行われた
