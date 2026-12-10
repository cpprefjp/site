# has_automatic_storage_duration
* meta[meta header]
* std::meta[meta namespace]
* function[meta id-type]
* cpp26[meta cpp]

```cpp
namespace std::meta {
  consteval bool has_automatic_storage_duration(info r);
}
```
* info[link info.md]

## 概要
自動記憶域期間を持つかを判定する。


## 戻り値
`r`が自動記憶域期間を持つオブジェクトまたは変数を表す場合に`true`を返す。そうでなければ`false`を返す。


## 例
```cpp example
#include <meta>

int global;

int main() {
  int local;
  static_assert(std::meta::has_automatic_storage_duration(^^local));
  static_assert(!std::meta::has_automatic_storage_duration(^^global));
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


## 参照
- [P2996R13 Reflection for C++26](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html)
