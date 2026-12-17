# get_ptr
* optional[meta header]
* std[meta namespace]
* optional[meta class]
* function[meta id-type]
* cpp29[meta cpp]

```cpp
// optional<T>版のオーバーロード
constexpr T* get_ptr() noexcept;             // (1) C++29
constexpr const T* get_ptr() const noexcept; // (2) C++29

// optional<T&>版のオーバーロード
constexpr T* get_ptr() const noexcept;       // (3) C++29
```

## 概要
有効値へのポインタを取得する。有効値を保持していない場合はヌルポインタを返す。

- (1) : `*this`が非`const`である場合に、有効値への非`const`ポインタを返す
- (2) : `*this`が`const`である場合に、有効値への`const`ポインタを返す
- (3) : `optional<T&>`の場合に、参照先へのポインタを返す

`optional<T>`では (1), (2) が定義され、`optional<T&>`では (3) のみが定義される。


## 効果
- (1), (2) : [`has_value()`](has_value.md)が`true`であれば有効値のアドレスを、`false`であればヌルポインタを返す
- (3) : 保持しているポインタを返す。無効値を保持している場合はヌルポインタとなる


## 例外
投げない


## 備考
- [`operator->()`](op_arrow.md)や[`operator*()`](op_deref.md)は有効値を保持していることが事前条件であり、保持していない場合の動作は未定義である。本関数は有効値を保持していなくても呼び出すことができ、その場合はヌルポインタを返す
- [`value()`](value.md)と異なり例外を送出しないため、フリースタンディング処理系でも使用できる


## 例
```cpp example
#include <optional>
#include <print>

int main()
{
  std::optional<int> a = 3;
  std::optional<int> b;

  std::println("{}", a.get_ptr() != nullptr);
  std::println("{}", b.get_ptr() == nullptr);

  // 取得したポインタを通して有効値を書き換えられる
  *a.get_ptr() = 5;
  std::println("{}", *a);
}
```
* get_ptr()[color ff0000]

### 出力
```
true
true
5
```


## バージョン
### 言語
- C++29

### 処理系
- [Clang](/implementation.md#clang): 24 [mark verified]
- [GCC](/implementation.md#gcc): 16.1 [mark noimpl]
- [Visual C++](/implementation.md#visual_cpp): 2026 Update 6 [mark noimpl]


## 関連項目
- [`value`](value.md)
- [`value_or`](value_or.md)
- [`operator*`](op_deref.md)
- [`operator->`](op_arrow.md)


## 参照
- [P4189R0 `get()`ing the pointer from `optional`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4189r0.html)
    - C++29で、このメンバ関数が追加された
