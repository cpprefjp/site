# rcu_obj_base
* rcu[meta header]
* class template[meta id-type]
* std[meta namespace]
* cpp26[meta cpp]

```cpp
namespace std {
  template<class T, class D = default_delete<T>>
  class rcu_obj_base;
}
```
* default_delete[link /reference/memory/default_delete.md]

## 概要
RCU機構の保護対象とする型の基底クラス。

使用するときは、`T`で`rcu_obj_base`を公開継承した上で派生クラス`T`を`rcu_obj_base`のテンプレート引数にする(CRTP)。


## 適格要件
- `T`は不完全型でもよいが、特殊化された`rcu_obj_base`のメンバが参照されるまでに完全型とすること。
- `D`は関数オブジェクト型であり、`D`型の値`d`と`T*`型の値`ptr`に対して式`d(ptr)`が有効であること。
- `D`型は要件 [`Cpp17DefaultConstructible`](/requirements/Cpp17DefaultConstructible.md.nolink) およ [`Cpp17MoveAssignable`](/requirements/Cpp17MoveAssignable.md.nolink) を満たすこと。


## メンバ関数

| 名前            | 説明           | 対応バージョン |
|-----------------|----------------|-------|
| [`(constructor)`](rcu_obj_base/op_constructor.md) | コンストラクタ | C++26 |
| `(destructor)` | デストラクタ | C++26 |
| [`operator=`](rcu_obj_base/op_assign.md) | 代入演算子 | C++26 |
| [`retire`](rcu_obj_base/retire.md) | オブジェクト回収をスケジュールする | C++26 |


## 例
```cpp example
#include <atomic>
#include <mutex>
#include <print>
#include <thread>
#include <rcu>

struct Data : std::rcu_obj_base<Data> {
  int m1, m2;

  Data(int m1, int m2) : m1(m1), m2(m2) {}
};

// 共有データを指すポインタ
std::atomic<Data*> data;

void reader()
{
  std::scoped_lock slk{std::rcu_default_domain()};
  // 共有データを読み取り(Read)
  Data *p = data;

  std::println("{} {}", p->m1, p->m2);
}

void updater()
{
  Data *newdata = new Data{1, 2};
  // 新しいデータで共有データを更新(Update)
  Data *old_data = data.exchange(newdata);

  // 古いデータを読み取り中のスレッドがなくなったタイミングで
  // データ領域の回収(メモリ解放)を行うようスケジューリングする
  old_data->retire();
}

int main()
{
  // 共有データ初期化
  Data *newdata = new Data{0, 0};
  data.store(newdata);

  // 共有データへ並行アクセス
  {
    std::jthread jt{[] {
      for (int i = 0; i < 3; i++) {
        reader();
      }
    }};
    updater();
  } // jtのデストラクタでスレッドの終了を待機する

  // 最後に残ったデータも回収する
  // (回収し忘れるとリークするので注意)
  data.load()->retire();
}
```
* std::rcu_obj_base[color ff0000]
* std::rcu_default_domain[link rcu_default_domain.md]
* retire()[link rcu_obj_base/retire.md]
* std::scoped_lock[link /reference/mutex/scoped_lock.md]
* exchange[link /reference/atomic/atomic/exchange.md]
* store[link /reference/atomic/atomic/store.md]
* data.load()[link /reference/atomic/atomic/load.md]

### 出力例
```
0 0
1 2
1 2
```


## バージョン
### 言語
- C++26

### 処理系
- [Clang](/implementation.md#clang): 24 (`-fexperimental-library`オプション指定) [mark verified]
- [GCC](/implementation.md#gcc): ??
- [Visual C++](/implementation.md#visual_cpp): ??

### 備考
- libc++では実験的機能として提供されており、使用するには`-fexperimental-library`オプションの指定が必要となる。


## 関連項目
- [`rcu_domain`](rcu_domain.md)


## 参照
- [P2545R4 Read-Copy Update(RCU)](https://open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2545r4.pdf)
