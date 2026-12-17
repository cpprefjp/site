# C++29

## 概要
C++29とは、2029年中に改訂される予定の、C++バージョンの通称である。

このバージョンは、策定中のためC++2dと呼ばれることがある。「(2020年代の4つ目のバージョンが) 202d年にリリースされる」という伏せ字として「d」が使われているが、3年周期に次のバージョンが策定されることが決まっているため、伏せ字になっている年数がずれることはない。


## 言語機能
### 変数

| 言語機能 | 説明 |
|----------|------|
| [浮動小数点演算のオーバーフローと無限大・NaNの扱いを明確化](/lang/cpp29/clarify_the_behavior_of_floating-point_overflow.md) | 無限大を表現できる浮動小数点型では、オーバーフローは未定義動作ではなく無限大を生成すると規定する。オーバーフローやNaNを新たに生成する演算は定数式にならず、無限大・NaNの伝播は定数式として扱える |

### 文字列

| 言語機能 | 説明 |
|----------|------|
| [名前付きユニバーサルキャラクタ名で使用できる別名を拡張](/lang/cpp29/more_named_universal_character_escapes.md) | `\N{…}`に指定できる文字名の別名の分類制限を撤廃し、`\N{NBSP}`のような略称 (abbreviation) なども使用できるようにする |

### 制御構文

| 言語機能 | 説明 |
|----------|------|
| [コルーチンのpromise型で`return_value`と`return_void`の両方の宣言を許可](/lang/cpp29/return_value_and_return_void_are_not_mutually_exclusive.md) | 1つのコルーチン内に、値をともなう`co_return`文とともなわない`co_return`文を混在させられるようにする |
| [ラベルを指定する`break`文・`continue`文を追加](/lang/cpp29/break_label_and_continue_label.md.nolink) | `break ラベル;`・`continue ラベル;`と書いて、入れ子になったループや`switch`文の外側へ一度に抜けられるようにする。あわせてラベルを書ける位置の制限を緩和する |


### 関数

| 言語機能 | 説明 |
|----------|------|
| [ラムダ式のキャプチャが書かれた順に初期化されることを保証](/lang/cpp29/lexical_order_for_lambdas.md) | 明示的なキャプチャに対応するクロージャ型のメンバ変数が、キャプチャを書いた順に宣言・初期化され、逆順に破棄されることを保証する |
| [例外を送出しうる例外指定をもつ解放関数を不適格とする](/lang/cpp29/deallocation_functions_with_throwing_exception_specification_are_ill_formed.md) | `operator delete`などの解放関数に、`noexcept(false)`のような例外を送出しうる例外指定を付けることを不適格とする。解放関数からの例外送出による未定義動作へ到達する経路を、宣言の時点で排除する |

### クラス

| 言語機能 | 説明 |
|----------|------|
| [基底クラスのメンバ変数に対する指示付き初期化を許可](/lang/cpp29/designated-initializers_for_base_classes.md) | `B{.a=1, .b=2}`のように、集成体の指示付き初期化で基底クラスのメンバ変数を直接指定できるようにする。基底クラス部分を初期化する指示なし初期化子との混在も許可する |
| [後置インクリメント・デクリメント演算のdefault定義](/lang/cpp29/defaulting_postfix_increment_and_decrement_operations.md) | 後置`++`／`--`を`= default`で定義（前置版から自動生成）できるようにする |
| [default定義する演算子関数で戻り値型のプレースホルダを許可](/lang/cpp29/deduced_return_types_for_defaulted_operator_functions.md.nolink) | `auto& operator=(const A&) = default;`のように、推論結果が本来の戻り値型と一致する場合に限り、`= default`で定義する演算子関数に`auto`・`auto&`などのプレースホルダ型を書けるようにする |
| [default定義できる代入演算子のシグネチャを制限](/lang/cpp29/adding_restrictions_to_defaulted_assignment_operator_functions.md) | `A& operator=(const A&) && = default`のような右辺値修飾やCV修飾された代入演算子のdefault定義を不適格とする。これらの代入演算子を自分で定義することは引き続きできる |
| [仮想関数への事前条件・事後条件の指定を許可](/lang/cpp29/contracts_for_virtual_functions.md) | C++26で不適格とされていた、仮想関数への事前条件`pre`・事後条件`post`の指定を許可する。仮想関数呼び出しでは、静的に選択された関数と実際に呼び出される関数の両方のアサーションが評価される |

### テンプレート

| 言語機能 | 説明 |
|----------|------|
| [extern "C"の中でのテンプレートの宣言を許可](/lang/cpp29/language_linkage_for_templates.md) | テンプレートがC言語リンケージを持つことを禁止する規定を削除し、`extern "C"`の中でテンプレートを宣言できるようにする。C言語リンケージの関数ポインタ型を、テンプレートパラメータに依存する形で書けるようになる |
| [requires式の複合要件で条件付き`noexcept`指定を許可](/lang/cpp29/conditional_noexcept_specifiers_in_compound_requirements.md) | requires式の複合要件で、`{ 式 } noexcept(定数式)`形式の条件付き`noexcept`指定を書けるようにする |
| [テンプレートテンプレートパラメータのパックへのインデックスアクセスを許可](/lang/cpp29/pack_indexing_for_template_names.md) | テンプレートテンプレートパラメータのパックに`TT...[N]`形式でインデックスアクセスできるようにする |

### 定数式

| 言語機能 | 説明 |
|----------|------|
| [consteval-only型の規則をconsteval-only値の規則へ置き換え](/lang/cpp29/consteval-only_values.md) | リフレクションが実行時へ漏れることを防ぐ規則を、型ベースから値ベースへ変更する |

### 並行・並列処理

| 言語機能 | 説明 |
|----------|------|
| [整数からポインタへの変換とポインタの由来の扱いを規定](/lang/cpp29/nondeterministic_pointer_provenance.md) | 整数からポインタへの変換では、その整数へ変換できるポインタ値のうち、プログラムの動作が定義される値が選択されると規定する |
| [無効なポインタ値の読み書き・コピーを定義された動作とする](/lang/cpp29/invalid_pointer_operations.md) | 無効なポインタ値の使用のうち、間接参照は未定義動作、比較などは処理系定義のままとし、読み込み・書き込み・コピーなどそれ以外の操作を定義された動作とする |
| [アトミック操作とvolatileアクセスでの無効なポインタ値の扱いを規定](/lang/cpp29/pointer_lifetime-end_zap_proposed_solutions.md) | アトミックポインタの操作やvolatileアクセスの結果が無効なポインタ値となる場合、整数への往復変換を経た有効なポインタ値になると規定する。解放と並行してポインタを扱うロックフリーアルゴリズムを定義された動作にする |

### プリプロセッサ

| 言語機能 | 説明 |
|----------|------|
| [`#embed`に`offset`パラメータを追加](/lang/cpp29/embed_offset_parameter.md) | `#embed`のパラメータとして、リソースの先頭から指定した要素数を読み飛ばす`offset`を追加する |

### 未定義動作

| 言語機能 | 説明 |
|----------|------|
| [未定義動作とIFNDRの一覧を規格の付録に追加](/lang/cpp29/undefined_behavior_and_ifndr_annexes.md) | コア言語で明示的に規定されているすべての未定義動作と、診断不要で不適格 (IFNDR) となるすべての規則を、安定した名前・説明・コード例付きで列挙する参考情報の付録を追加する |

### ソースコード

| 言語機能 | 説明 |
|----------|------|
| [数学互換記法の文字を識別子として許可](/lang/cpp29/adjust_identifier_following_new_Unicode_recommendations.md) | Unicodeの新しい勧告に従い、`∇f`や`x²`のような数学記法の文字（ID_Compat_Math_Start／Continueプロパティを持つ文字）を識別子に使用できるようにする |
| [8進数リテラルに`0o`接頭辞を追加](/lang/cpp29/octal_literals_with_0o_prefix.md.nolink) | `0o14`のように接頭辞`0o`・`0O`で8進数リテラルを書けるようにする。従来の`0`で始まる8進数リテラルは、10進数と誤読されやすいため非推奨とする（`0`そのものを除く） |



## ライブラリ更新の概要
### 整数
- 任意定義だった[`std::intptr_t`](/reference/cstdint/intptr_t.md) / [`std::uintptr_t`](/reference/cstdint/uintptr_t.md)型を必須定義とする

### 文字列
- [`std::format()`](/reference/format/format.md)関数での浮動小数点数の規定の出力形式を修正
    - これまでの既定書式が最短文字数を基準としていたため、`100000.0`→`"1e+05"`なのに`120000.0`→`"120000"`と一貫していない出力になっていたのを修正
    - また、大きな値で`1234567890123456774144`のような無意味な桁（garbage digits）がでる問題について、固定表記か指数表記かの切り替え基準を「値の大きさ（指数範囲 `[10⁻⁴, 10ⁿ)`）」に変更して修正した

### ビット操作
- [`<bit>`](/reference/bit.md)に、以下のビット操作関数を追加
    - ビット列の並びを反転する[`std::bit_reverse()`](/reference/bit/bit_reverse.md)関数
    - 指定した下位ビットパターンを繰り返す[`std::bit_repeat()`](/reference/bit/bit_repeat.md)関数
    - 指定したマスクで立っている一のビットを下位に詰める[`std::bit_compress()`](/reference/bit/bit_compress.md)関数
    - 下位ビットを指定したマスクが立っている位置へ展開する[`std::bit_expand()`](/reference/bit/bit_expand.md)関数
    - 未定義動作にならないビットシフト[`std::shl()`](/reference/bit/shl.md)関数と[`std::shr()`](/reference/bit/shr.md)関数

### コンテナ
- [`std::map`](/reference/map/map.md) / [`std::unordered_map`](/reference/unordered_map/unordered_map.md) / [`std::flat_map`](/reference/flat_map/flat_map.md)クラスに、[`std::optional`](/reference/optional/optional.md)`<要素への参照>`を返す検索メンバ関数[`lookup()`](/reference/map/map/lookup.md)を追加
- [`std::ranges::view_interface`](/reference/ranges/view_interface.md)クラスに、境界チェック付きでランダムアクセスをするメンバ関数[`at()`](/reference/ranges/view_interface/at.md)を追加
- [`std::mdspan`](/reference/mdspan/mdspan.md)クラス向けのアルゴリズムとして[`std::copy()`](/reference/mdspan/copy.md)と[`std::fill()`](/reference/mdspan/fill.md)を追加
- Rangeを型消去して保持する[`std::ranges::any_view`](/reference/ranges/any_view.md.nolink)クラスを追加
- Rangeから開始位置と終了位置を指定して部分Rangeを取り出す[`std::views::slice`](/reference/ranges/slice_view.md.nolink)アダプタを追加

### ユーティリティ
- [`std::optional`](/reference/optional/optional.md)クラスに、値を保持していればその値へのポインタ、保持していなければヌルポインタを返す[`get_ptr()`](/reference/optional/optional/get_ptr.md.nolink)メンバ関数を追加

### 数値
- [`<numeric>`](/reference/numeric.md)に、キャリーなし乗算（GF(2)上の多項式乗算）を行う[`std::clmul()`](/reference/numeric/clmul.md)関数と[`std::widening_clmul()`](/reference/numeric/widening_clmul.md)関数、その結果を上位半分と下位半分の組で表す[`std::wide_result`](/reference/numeric/wide_result.md)クラスを追加

### メモリ
- [`<memory>`](/reference/memory.md)ヘッダに、ポインタのタグ付けを行う[`std::pointer_tag_pair`](/reference/memory/pointer_tag_pair.md)クラスとその関連機能を追加

### エラーハンドリング
- [`std::expected`](/reference/expected/expected.md)クラスに、エラー値を保持しているかを判定するメンバ関数[`has_error()`](/reference/expected/expected/has_error.md)を追加
- [`std::error_code`](/reference/system_error/error_code.md)クラスを[`std::format()`](/reference/format/format.md)で出力できるよう、[`formatter`特殊化](/reference/system_error/error_code/formatter.md)を追加。あわせて、カテゴリ名とエラーメッセージのエンコーディングが未規定だった問題を修正

### 並行・並列
- [`std::thread`](/reference/thread/thread.md)クラスと[`std::jthread`](/reference/thread/jthread.md)クラスに、スレッド名を設定する[`name_hint`](/reference/thread/thread/name_hint.md)とスタックサイズを設定する[`stack_size_hint`](/reference/thread/thread/stack_size_hint.md)のスレッド属性を追加
- SIMDデータ用に連番を生成する[`std::simd::iota`](/reference/simd/iota.md)変数テンプレートを追加
- [`<bit>`](/reference/bit.md)ヘッダと同様に、[`<simd>`](/reference/simd.md)ヘッダにも、以下のビット操作関数を追加
    - ビット列の並びを反転する[`std::simd::bit_reverse()`](/reference/simd/bit_reverse.md)関数
    - 指定した下位ビットパターンを繰り返す[`std::simd::bit_repeat()`](/reference/simd/bit_repeat.md)関数
    - 指定したマスクで立っている一のビットを下位に詰める[`std::simd::bit_compress()`](/reference/simd/bit_compress.md)関数
    - 下位ビットを指定したマスクが立っている位置へ展開する[`std::simd::bit_expand()`](/reference/simd/bit_expand.md)関数
    - 未定義動作にならないビットシフト[`std::simd::shl()`](/reference/simd/shl.md)関数と[`std::simd::shr()`](/reference/simd/shr.md)関数
- 各要素をキャリーなし乗算する[`std::simd::clmul()`](/reference/simd/clmul.md)関数を追加
- [`<hazard_pointer>`](/reference/hazard_pointer.md)に、複数のハザードポインタをまとめて構築・破棄する[`std::make_hazard_pointer_batch()`](/reference/hazard_pointer/make_hazard_pointer_batch.md)関数と[`std::clear_hazard_pointer_batch()`](/reference/hazard_pointer/clear_hazard_pointer_batch.md)関数を追加
- [`<hazard_pointer>`](/reference/hazard_pointer.md)に、回収を待ち合わせるための[`std::hazard_pointer_cohort`](/reference/hazard_pointer/hazard_pointer_cohort.md.nolink)クラスと、保護されていないオブジェクトの回収を試みる[`std::hazard_pointer_try_reclamation()`](/reference/hazard_pointer/hazard_pointer_try_reclamation.md.nolink)関数を追加。あわせて[`std::hazard_pointer_obj_base`](/reference/hazard_pointer/hazard_pointer_obj_base.md)クラスに、回収予約先のコホートを指定する[`retire_to_cohort()`](/reference/hazard_pointer/hazard_pointer_obj_base/retire_to_cohort.md.nolink)メンバ関数を追加

### 非推奨化
- [`<iostream>`](/reference/iostream.md)において、`signed char` / `unsigned char`の入出力を非推奨化。[`std::int8_t`](/reference/cstdint/int8_t.md) / [`std::uint8_t`](/reference/cstdint/uint8_t.md)の別名として扱われるこれらの型の入出力で、整数型であることを期待して予期せぬ結果を招く可能性があった
