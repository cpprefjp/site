# contracts
* contracts[meta header]
* cpp26[meta cpp]

## 概要
`<contracts>`ヘッダでは、C++における契約プログラミングのサポートを提供する。

契約プログラミングは、関数やクラスの前提条件、事後条件、およびアサーションを明示的に指定するプログラミング手法である。これらの条件が満たされない場合、プログラムは契約違反を報告する。

このヘッダで提供される機能は、ユーザー定義の契約違反ハンドラ（`handle_contract_violation`関数）を記述するために使用することを主な目的としており、契約アサーション（`pre`、`post`、`contract_assert`）を記述するためにこのヘッダをインクルードする必要はない。ただし、契約アサーションに[`enforced`](contracts/controls/enforced.md)ラベルを指定する場合は、そのラベル名が通常の名前探索で解決されるため、このヘッダのインクルードが必要となる。


## フリースタンディング
このヘッダは、フリースタンディング処理系でも使用できる。本ヘッダが提供する全ての機能がフリースタンディング処理系で使用可能である。

このヘッダのすべての宣言は名前空間`std::contracts`に属する。

## 列挙型

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`assertion_kind`](contracts/assertion_kind.md) | 契約アサーションの種類（enum） | C++26 |
| [`evaluation_semantic`](contracts/evaluation_semantic.md) | 契約アサーションの評価セマンティクス（enum） | C++26 |
| [`detection_mode`](contracts/detection_mode.md) | 契約違反の検出方法（enum） | C++26 |

## クラス

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`contract_violation`](contracts/contract_violation.md) | 契約違反に関する情報 (class) | C++26 |

## 関数

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`invoke_default_contract_violation_handler`](contracts/invoke_default_contract_violation_handler.md) | デフォルトの契約違反ハンドラを呼び出す（function） | C++26 |

## 変数

| 名前 | 説明 | 対応バージョン |
|------|------|----------------|
| [`controls::enforced`](contracts/controls/enforced.md) | 契約アサーションの評価セマンティクスを終了セマンティクスに限定するラベル (variable) | C++26 |

## 機能テストマクロ

| マクロ名 | 値 | 説明 | 対応バージョン |
|----------|-----|------|----------------|
| `__cpp_lib_contracts` | `202611L` | `<contracts>`ヘッダが利用可能かを検出する | C++26 |
| [`__cpp_lib_replaceable_contract_violation_handler`](contracts/cpp_lib_replaceable_contract_violation_handler.md) | `202603L` or `0` | 契約違反ハンドラを置き換えられるかを検出する。置き換えられる場合は`202603L`、置き換えられない場合は`0`となる | C++26 |

言語機能（`pre`、`post`、`contract_assert`構文）の検出には`__cpp_contracts`マクロを使用する。ライブラリと言語機能は異なるベンダーから提供される可能性があるため、別々のマクロが用意されている。

## バージョン
### 言語
- C++26

### 処理系
- [Clang](/implementation.md#clang): ??
- [GCC](/implementation.md#gcc): ??
- [Visual C++](/implementation.md#visual_cpp): ??

## 関連項目
- [契約プログラミング](/lang/cpp26/contracts.md)

## 参照
- [P2900R14 Contracts for C++](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2900r14.pdf)
- [P3886R0 Wording for AT1-057](https://open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3886r0.pdf)
    - C++26で、契約違反ハンドラを置き換えられるかを検出する機能テストマクロ`__cpp_lib_replaceable_contract_violation_handler`が追加された
- [P4451R2 Early Adoption of an Always-Enforced Label](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4451r2.pdf)
    - C++26で、契約アサーションの評価セマンティクスを終了セマンティクスに限定する`std::contracts::controls::enforced`が追加され、`__cpp_lib_contracts`が`202611L`に更新された
