# C++26

## 概要
C++26とは、2026年中に改訂される予定の、C++バージョンの通称である。

このバージョンは、策定中のためC++2cと呼ばれることがある。「(2020年代の3つ目のバージョンが) 202c年にリリースされる」という伏せ字として「c」が使われているが、3年周期に次のバージョンが策定されることが決まっているため、伏せ字になっている年数がずれることはない。


## 言語機能
### 変数

| 言語機能 | 説明 |
|----------|------|
| [`std::initializer_list`の配列を静的記憶域に配置する](/lang/cpp26/static_storage_for_braced_initializers.md) | `std::vector v = {1, 2, 3};`のような初期化で初期化子リストを静的記憶域に配置することで無駄なコピーをなくす |
| [宣言のみで使用しない変数の名前として`_`をサポート](/lang/cpp26/nice_placeholder_with_no_name.md) | 変数名`_`は暗黙で`[[maybe_unused]]`が指定される |
| [不完全型へのポインタに対する`delete`を不適格とする](/lang/cpp26/deleting_a_pointer_to_an_incomplete_type_should_be_ill-formed.md) | 未定義動作を引き起こす操作をコンパイルエラーとする |
| [返却された左辺値から暗黙変換された一時オブジェクトが参照に束縛されることを禁止する](/lang/cpp26/disallow_binding_a_returned_glvalue_to_a_temporary.md) | 寿命切れの変数によって引き起こされるバグを防止する |
| [要素数不明の配列を集成体初期化する規則を明確化](/lang/cpp26/clarifying_rules_for_brace_elision_in_aggregate_initialization.md) | 配列要素の集成体初期化で`{}`が省略された場合の矛盾していた規定を修正 |
| [未初期化変数の読み取りをエラー性動作とする](/lang/cpp26/erroneous_behavior_for_uninitialized_reads.md) | 初期化されていない自動変数の読み取りの安全性を規定する |
| [構造化束縛でパックを導入できるようにする](/lang/cpp26/structured_bindings_can_introduce_a_pack.md) | タプルを分解する際に複数の変数をパックとして宣言できるようにする。`auto [a, ...xs] = f();` |


### 文字列

| 言語機能 | 説明 |
|----------|------|
| [文字列リテラルの文字エンコーディング失敗を不適格とする](/lang/cpp26/making_non-encodable_string_literals_ill-formed.md) | 文字列リテラルのエンコーディング時に文字表現が失われる場合にコンパイルエラーにする |
| [コンパイル時にのみ使用される文字列の扱いを明確化](/lang/cpp26/unevaluated_strings.md) | `static_assert`や`[[deprecated]]`などで使用されるコンパイル時の文字列について、文字コードの指定を禁止し、実行時エンコーディングが行われないことを規定 |


### 分岐・ループ

| 言語機能 | 説明 |
|----------|------|
| [条件式での構造化束縛の使用を許可](/lang/cpp26/structured_binding_declaration_as_a_condition.md) | 式全体を`bool`値に変換できる場合に条件式で構造化束縛を使用できることとする |
| [空の無限ループは未定義動作ではないと規定](/lang/cpp26/trivial_infinite_loops_are_not_undefined_behavior.md) | 並行プログラムの進行保証などを考慮して空の無限ループを未定義動作ではないものとする |


### 関数


| 言語機能 | 説明 |
|----------|------|
| [関数宣言を削除する理由を指定できるようにする](/lang/cpp26/delete_reason.md) | `f() = delete("reason");` |
| [契約プログラミングをサポートする](/lang/cpp26/contracts.md) | 関数の事前条件、事後条件、不変条件を記述できるようにする |
| [契約アサーションに`enforced`ラベルを指定できるようにする](/lang/cpp26/contracts.md) | `pre<std::contracts::controls::enforced>(x > 0)`のようにラベルを指定して、その契約アサーションの評価セマンティクスを終了セマンティクス (`enforce`、`quick_enforce`) に限定する |


### クラス

| 言語機能 | 説明 |
|----------|------|
| [共用体の特殊メンバ関数のトリビアル化](/lang/cpp26/trivial_unions.md) | 非トリビアルな型をメンバにもつ共用体のデフォルトコンストラクタとデストラクタをトリビアルにし、未初期化ストレージとして使用可能にする |
| [共用体メンバの生存期間規則の調整](/lang/cpp26/adjustments_to_union_lifetime_rules.md) | 共用体の先頭メンバの生存期間を暗黙に開始する規則を撤回して`std::start_lifetime()`による明示的な開始へ変更し、生存期間外の要素を含む配列メンバを定数式で許可する |
| [配置newの解放処理を明確化](/lang/cpp26/clarifying_placement_new_deallocation.md) | 配置`new`で確保したメモリの解放処理の取り扱いに関するルールを明確化する |


### 属性

| 言語機能 | 説明 |
|----------|------|
| [属性の無視性を見直し](/lang/cpp26/on_the_ignorability_of_standard_attributes.md) | 構文として適格な属性のみを無視できるようにし、そうでない属性の使用を不適格とする |
| [構造化束縛への属性を許可](/lang/cpp26/attributes_for_structured_bindings.md) | `auto [a, b [[maybe_unused]], c] = f();`のように構造化束縛の要素に対して属性を付加できるようにする |


### テンプレート

| 言語機能 | 説明 |
|----------|------|
| [パラメータパックへのインデックスアクセスを許可](/lang/cpp26/pack_indexing.md) | 可変引数テンプレートのパラメータパックに添字アクセスできるようにする |
| [制約式内での畳み込み式の順序付け](/lang/cpp26/ordering_of_constraints_involving_fold_expressions.md) | 畳み込み式を含む制約の包摂関係を認識できるようにし、オーバーロード解決の曖昧さを解消する |
| [可変引数テンプレートで`friend`宣言をできるようにする](/lang/cpp26/variadic_friends.md) | クラステンプレートの可変引数テンプレートでまとめて`friend`宣言できるようにする |
| [コンセプトと変数テンプレートをテンプレート引数として渡せるようにする](/lang/cpp26/concept_and_variable-template_template-parameters.md) | テンプレートテンプレートパラメータとして、クラステンプレートやエイリアステンプレートに加え、コンセプトと変数テンプレートも渡せるようにする |
| [可変引数テンプレートの半順序を再検討する](/lang/cpp26/reconsider_partial_ordering_of_variadic_templates.md) | 可変引数テンプレートの部分特殊化の半順序ルールを再検討して、より一貫したルールにする |
| [テンプレートテンプレートパラメータに対するクラステンプレートパラメータ引数推論](/lang/cpp26/class_template_argument_deduction_for_type_template_template_parameters.md) | テンプレートテンプレートパラメータからクラステンプレート引数を推論できるようにクラステンプレートのテンプレート引数推論を拡張する |
| [SFINAEが適用される「直接文脈」を定義](/lang/cpp26/define_immediate_context.md) | テンプレートの置換失敗がエラーにならない範囲を「直接文脈」として正式に定義し、デフォルト引数・`noexcept`指定・契約指定子の中での置換失敗がコンパイルエラーとなることを明確化する |
| [標準ライブラリの型を構造的型として指定できるようにする](/lang/cpp26/pragmatic_approach_to_standard_structural_types.md.nolink) | [構造的型](/lang/cpp20/class_types_in_non-type_template_parameters.md)の分類に「ライブラリ節が構造的型として指定したクラス型」を追加し、メンバ変数が公開されていない標準ライブラリの型も定数テンプレートパラメータとして使えるようにする |


### 定数式

| 言語機能 | 説明 |
|----------|------|
| [静的リフレクション](/lang/cpp26/reflection.md) | リフレクション演算子`^^`と`std::meta::info`型によりコンパイル時にさまざまな情報を取得できる |
| [同じ名前空間スコープのusing宣言を通したリフレクションを許可](/lang/cpp26/selectively_transparent_using-declarators.md.nolink) | `namespace N { using N::f; }`のように、using宣言が自身の名前空間スコープの宣言を導入している場合に限り、`^^N::f`のリフレクションを許可する。間にインライン名前空間・無名名前空間を挟む場合も含む |
| [コンパイル時のタプルやリストを展開処理する`template for`文](/lang/cpp26/expansion_statements.md) | タプル・構造体・Range・パラメータパックなどの各要素に対してコンパイル時に文を展開する`template for`文を追加 |
| [定数式での`void*`からポインタ型へのキャストを許可](/lang/cpp26/constexpr_cast_from_voidptr.md) | 型消去のために`void*`からポインタ型へのキャストを許可する |
| [`static_assert`の診断メッセージにユーザーが生成した文字列の指定を許可](/lang/cpp26/user-generated_static_assert_messages.md) | `constexpr`な`S.size()`と`S.data()`メンバ関数をもつオブジェクトをコンパイル時文字列として指定できるようにする |
| [`constexpr`配置`new`](/lang/cpp26/constexpr_placement_new.md) | 定数式の文脈での配置`new`を許可 |
| [`constexpr`構造化束縛の許可と、`constexpr`参照の制限緩和](/lang/cpp26/constexpr_structured_bindings_and_references_to_constexpr_variables.md) | 定数式に対する構造化束縛を許可し、関連して`constexpr`参照の制限を緩和して自動変数も参照できるようにする |
| [定数評価での例外送出を許可](/lang/cpp26/allowing_exception_throwing_in_constant-evaluation.md) | 定数式の文脈での例外の送出と捕捉を許可 |
| [`constexpr`仮想継承を許可](/lang/cpp26/constexpr_virtual_inheritance.md) | 定数式の文脈での仮想継承を許可 |
| [定数評価の開始・終了タイミングを明確化](/lang/cpp26/constant_evaluation_when.md.nolink) | 定数評価がどのタイミングで開始・終了するかを明確化し、constexprコンテキストの規則を整える |


### プリプロセッサ

| 言語機能 | 説明 |
|----------|------|
| [ファイルを読み込む`#embed`命令を追加](/lang/cpp26/embed.md) | バイナリファイルをインクルードするメカニズム。`#include`とちがって読み出しサイズなどの柔軟な指定ができる |
| [プリプロセッサ仕様での「未定義動作」を不適格 (診断不要) に変更](/lang/cpp26/preprocessing_is_never_undefined.md) | プリプロセッサとレキサーの文脈での「未定義動作」用語を不適格 (診断不要) に変更 |
| [`#line`ディレクティブの制約を現実の実装に合わせて緩和する](/lang/cpp26/line_is_not_in_line_with_existing_implementation.md) | `#line 0`や`#line 2147483648`のような行番号指定を不適格としていたが、条件付きサポートとして許可する |


### ソースコード

| 言語機能 | 説明 |
|----------|------|
| [基本文字集合に@、$、\`を追加](/lang/cpp26/add_atsign_dollar_graveaccent_to_the_basic_character_set.md) | C言語との互換性のためにこれらの文字を基本文字集合に追加 |


### モジュール

| 言語機能 | 説明 |
|----------|------|
| [モジュール宣言でのモジュール名のマクロ展開を禁止する](/lang/cpp26/module_declarations_shouldnt_be_macros.md) | `export module MACRO_NAME;`を禁止 |
| [`main`関数をグローバルモジュールに含められるようにする](/lang/cpp26/allow_attaching_main_to_the_global_module.md) | `main`関数に`extern "C++"`を指定できるようにすることで名前付きモジュールに含められるようにする |
| [モジュール宣言より前での`#line`ディレクティブの使用を許可する](/lang/cpp26/allow_line_before_module_declarations.md) | モジュール宣言より前での`#line`ディレクティブの使用を禁止していたのは過度な制限だった |


### 機能の非推奨化

| 言語機能 | 説明 |
|----------|------|
| [先行するカンマのない省略記号を非推奨化](/lang/cpp26/the_oxford_variadic_comma.md) | `void f(int, ...);`はOK。`void f(int...);`は非推奨 |


### 機能の削除

| 言語機能 | 説明 |
|----------|------|
| [非推奨だった組み込み配列の比較を削除](/lang/cpp26/remove_deprecated_array_comparisons.md) | C++20で非推奨となっていた配列比較を削除 |
| [非推奨となっていた列挙型の算術変換を削除](/lang/cpp26/remove_deprecated_arithmetic_conversion_on_enumerations.md) | C++20から非推奨となっていた列挙値への算術演算で算術型に暗黙変換される仕様を削除 |


## ライブラリ更新の概要
### 新ライブラリ
- 文字列エンコーディングを識別するライブラリとして、[`<text_encoding>`](/reference/text_encoding.md)を追加
- 要素のメモリ位置が安定するシーケンスコンテナのライブラリとして[`<hive>`](/reference/hive.md)を追加
- 並行処理におけるデータの参照・更新を行うRCU (Read Copy Update) のライブラリとして、[`<rcu>`](/reference/rcu.md)を追加
- 並行処理において参照中のデータが更新されないよう保護するハザードポインタのライブラリとして、[`<hazard_pointer>`](/reference/hazard_pointer.md)を追加
- データ並列ライブラリとして、[`<simd>`](/reference/simd.md)を追加
- デバッグサポートのライブラリとして[`<debugging>`](/reference/debugging.md)を追加
- 線形代数ライブラリとして[`<linalg>`](/reference/linalg.md)を追加
- コンパイル時に容量を固定する可変長配列クラスのライブラリとして[`<inplace_vector>`](/reference/inplace_vector.md)を追加
- C23の互換ライブラリとして、ビット操作ライブラリ[`<stdbit.h>`](/reference/stdbit.h.md)と、検査付き整数演算ライブラリ[`<stdckdint.h>`](/reference/stdckdint.h.md)を追加。`<cstd…>`形式のライブラリは追加されない


### 全体
- 標準ライブラリに付加された、戻り値を無視した際に警告を出力する[`[[nodiscard]]`属性](/lang/cpp17/nodiscard.md)を削除
- 以下の型を[構造的型](/lang/cpp20/class_types_in_non-type_template_parameters.md)として指定し、定数テンプレートパラメータとして使用できるようにした
    - [`std::basic_string_view`](/reference/string_view/basic_string_view.md)
    - [`std::span`](/reference/span/span.md)
    - [`std::tuple`](/reference/tuple/tuple.md)
    - [`std::optional`](/reference/optional/optional.md)
    - [`std::variant`](/reference/variant/variant.md)


### コンテナ
- [`std::vector<bool>::reference`](/reference/vector/vector.md)のプロキシ操作として、`const`修飾付きの代入と`swap()`メンバ関数を追加
- [`std::mdspan`](/reference/mdspan/mdspan.md)から部分ビューを取り出す[`std::submdspan()`](/reference/mdspan/submdspan.md)を追加
- [`std::submdspan()`](/reference/mdspan/submdspan.md)のスライス指定子として、取り出す要素数とストライド幅を指定する[`std::extent_slice`](/reference/mdspan/extent_slice.md)と、取り出し元の半開区間とストライド幅を指定する[`std::range_slice`](/reference/mdspan/range_slice.md)を追加
- [`std::mdspan`](/reference/mdspan/mdspan.md)に、インデックスを指定して要素を取り出す[`at()`](/reference/mdspan/mdspan/at.md)メンバ関数を追加
- [`std::mdspan`](/reference/mdspan/mdspan.md)に対する[`std::dextents`](/reference/mdspan/extents.md)指定の冗長さを解決する[`std::dims`](/reference/mdspan/extents.md)を追加
- [`std::mdspan`](/reference/mdspan/mdspan.md)のレイアウトとして、[`std::layout_left_padded`](/reference/mdspan/layout_left_padded.md)と[`std::layout_right_padded`](/reference/mdspan/layout_right_padded.md)を追加
- [`<mdspan>`](/reference/mdspan.md)に、要素アクセスにアライメント保証を与える[`std::aligned_accessor`](/reference/mdspan/aligned_accessor.md)を追加
- [`std::span`](/reference/span/span.md)に、インデックスアクセスのための[`at()`](/reference/span/span/at.md)メンバ関数を追加
- 連想コンテナの以下のメンバ関数に、一時オブジェクトが生成されるコストを抑える拡張を追加
    - [`std::map`](/reference/map/map.md)
        - [`operator[]`](/reference/map/map/op_at.md)
        - [`at()`](/reference/map/map/at.md)
        - [`try_emplace()`](/reference/map/map/try_emplace.md)
        - [`insert_or_assign()`](/reference/map/map/insert_or_assign.md)
    - [`std::set`](/reference/set/set.md)
        - [`insert()`](/reference/set/set/insert.md)
    - [`std::unordered_map`](/reference/unordered_map/unordered_map.md)
        - [`operator[]`](/reference/unordered_map/unordered_map/op_at.md)
        - [`at()`](/reference/unordered_map/unordered_map/at.md)
        - [`try_emplace()`](/reference/unordered_map/unordered_map/try_emplace.md)
        - [`insert_or_assign()`](/reference/unordered_map/unordered_map/insert_or_assign.md)
        - [`bucket()`](/reference/unordered_map/unordered_map/bucket.md)
    - [`std::unordered_multimap`](/reference/unordered_map/unordered_multimap.md)
        - [`bucket()`](/reference/unordered_map/unordered_multimap/bucket.md)
    - [`std::unordered_set`](/reference/unordered_set/unordered_set.md)
        - [`insert()`](/reference/unordered_set/unordered_set/insert.md)
        - [`bucket()`](/reference/unordered_set/unordered_set/bucket.md)
    - [`std::unordered_multiset`](/reference/unordered_set/unordered_multiset.md)
        - [`bucket()`](/reference/unordered_set/unordered_multiset/bucket.md)
- [`std::span`](/reference/span/span.md)と[`std::mdspan`](/reference/mdspan/mdspan.md)の推論補助を改善
- [`std::views::concat`](/reference/ranges/concat_view.md)を追加
- [`std::views::cache_latest`](/reference/ranges/cache_latest_view.md)を追加
- [`std::views::as_input`](/reference/ranges/as_input_view.md)を追加。これはパフォーマンス向上のために、Rangeを入力Rangeかつ非[`common_range`](/reference/ranges/common_range.md) (イテレータと番兵の型を別する) に変換する
- Range関係の、償却定数時間での要素追加を行う機能を追加
    - 各viewクラスに`reserve_hint()`メンバ関数を追加
    - [`std::ranges::reserve_hint()`](/reference/ranges/reserve_hint.md)関数を追加
    - [`std::ranges::approximately_sized_range`](/reference/ranges/approximately_sized_range.md)コンセプトを追加
- インデックス列を生成する[`std::views::indices`](/reference/ranges/indices.md)を追加
- 連続イテレータのコンセプト[`contiguous_iterator`](/reference/iterator/contiguous_iterator.md)に、ポインタに変換できることを要件として追加
- [`std::initializer_list`](/reference/initializer_list/initializer_list.md)クラスを以下のように変更
    - 独自に定義されていた[`std::begin()`](/reference/initializer_list/initializer_list/begin_free.md) / [`std::end()`](/reference/initializer_list/initializer_list/end_free.md)のオーバーロードを削除 (`std::cbegin()`や`std::rend()`のようなオーバーロードがなかったため、ほかとの不整合があった)
    - メンバ関数[`data()`](/reference/initializer_list/initializer_list/data.md)を追加
    - メンバ関数[`empty()`](/reference/initializer_list/initializer_list/empty.md)を追加
- [`std::valarray`](/reference/valarray/valarray.md)クラスを以下のように変更
    - 独自に定義されていた[`std::begin()`](/reference/valarray/valarray/begin_free.md) / [`std::end()`](/reference/valarray/valarray/end_free.md)のオーバーロードを削除 (`std::cbegin()`や`std::rend()`のようなオーバーロードがなかったため、ほかとの不整合があった)
    - メンバ型`iterator` / `const_iterator`を追加
    - メンバ関数[`begin()`](/reference/valarray/valarray/begin.md) / [`end()`](/reference/valarray/valarray/end.md)を追加
- イテレータインタフェースの非メンバ関数[`std::begin()`](/reference/iterator/begin.md) / [`std::end()`](/reference/iterator/end.md) / [`std::cbegin()`](/reference/iterator/cbegin.md) / [`std::cend()`](/reference/iterator/cend.md) / [`std::rbegin()`](/reference/iterator/rbegin.md) / [`std::rend()`](/reference/iterator/rend.md) / [`std::crbegin()`](/reference/iterator/crbegin.md) / [`std::crend()`](/reference/iterator/crend.md) / [`std::size()`](/reference/iterator/size.md) / [`std::ssize()`](/reference/iterator/ssize.md) / [`std::empty()`](/reference/iterator/empty.md) / [`std::data()`](/reference/iterator/data.md)を以下のように変更
    - [`std::initializer_list`](/reference/initializer_list/initializer_list.md)型に対するオーバーロードを削除 (専用のオーバーロードを用意しなくても汎用オーバーロードが使用できるようになった)
    - 条件付き`noexcept`指定を追加
- Rangeインタフェースの非メンバ関数[`std::ranges::begin()`](/reference/ranges/begin.md) / [`std::ranges::end()`](/reference/ranges/end.md) / [`std::ranges::cbegin()`](/reference/ranges/cbegin.md) / [`std::ranges::cend()`](/reference/ranges/cend.md) / [`std::ranges::rbegin()`](/reference/ranges/rbegin.md) / [`std::ranges::rend()`](/reference/ranges/rend.md) / [`std::ranges::crbegin()`](/reference/ranges/crbegin.md) / [`std::ranges::crend()`](/reference/ranges/crend.md) / [`std::ranges::size()`](/reference/ranges/size.md) / [`std::ranges::ssize()`](/reference/ranges/ssize.md) / [`std::ranges::empty()`](/reference/ranges/empty.md) / [`std::ranges::data()`](/reference/ranges/data.md)を以下のように変更
    - [`std::initializer_list`](/reference/initializer_list/initializer_list.md)型に対するオーバーロードを削除 (専用のオーバーロードを用意しなくても汎用オーバーロードが使用できるようになった)
    - 条件付き`noexcept`指定を追加
- 以下のコンテナを`constexpr`に対応
    - [`std::deque`](/reference/deque/deque.md)
    - [`std::forward_list`](/reference/forward_list/forward_list.md)
    - [`std::list`](/reference/list/list.md)
    - [`std::map`](/reference/map/map.md) (ただし[`node_handle`](/reference/node_handle/node_handle.md)`::`[`key()`](/reference/node_handle/node_handle/key.md)を使用すると未定義動作)
    - [`std::multimap`](/reference/map/multimap.md) (ただし[`node_handle`](/reference/node_handle/node_handle.md)`::`[`key()`](/reference/node_handle/node_handle/key.md)を使用すると未定義動作)
    - [`std::set`](/reference/set/set.md)
    - [`std::multiset`](/reference/set/multiset.md)
    - [`std::unordered_map`](/reference/unordered_map/unordered_map.md) (ハッシュ関数のカスタム化が必要) (ただし[`node_handle`](/reference/node_handle/node_handle.md)`::`[`key()`](/reference/node_handle/node_handle/key.md)を使用すると未定義動作)
    - [`std::unordered_multimap`](/reference/unordered_map/unordered_multimap.md) (ハッシュ関数のカスタム化が必要) (ただし[`node_handle`](/reference/node_handle/node_handle.md)`::`[`key()`](/reference/node_handle/node_handle/key.md)を使用すると未定義動作)
    - [`std::unordered_set`](/reference/unordered_set/unordered_set.md) (ハッシュ関数のカスタム化が必要)
    - [`std::unordered_multiset`](/reference/unordered_set/unordered_multiset.md) (ハッシュ関数のカスタム化が必要)
    - [`std::flat_map`](/reference/flat_map/flat_map.md)
    - [`std::flat_multimap`](/reference/flat_map/flat_multimap.md)
    - [`std::flat_set`](/reference/flat_set/flat_set.md)
    - [`std::flat_multiset`](/reference/flat_set/flat_multiset.md)
    - [`std::queue`](/reference/queue/queue.md)
    - [`std::priority_queue`](/reference/queue/priority_queue.md)
    - [`std::stack`](/reference/stack/stack.md)


### アルゴリズム
- [`<algorithm>`](/reference/algorithm.md)と[`<memory>`](/reference/memory.md)のアルゴリズムを並列実行に対応
- [`<algorithm>`](/reference/algorithm.md)の以下のアルゴリズムを`constexpr`に対応
    - [`std::stable_sort()`](/reference/algorithm/stable_sort.md) / [`std::ranges::stable_sort()`](/reference/algorithm/ranges_stable_sort.md)
    - [`std::stable_partition()`](/reference/algorithm/stable_partition.md) / [`std::ranges::stable_partition()`](/reference/algorithm/ranges_stable_partition.md)
    - [`std::inplace_merge()`](/reference/algorithm/inplace_merge.md) / [`std::ranges::inplace_merge()`](/reference/algorithm/ranges_inplace_merge.md)
- [`<memory>`](/reference/memory.md)の以下のアルゴリズムを`constexpr`に対応
    - [`std::uninitialized_default_construct()`](/reference/memory/uninitialized_default_construct.md) / [`std::ranges::uninitialized_default_construct()`](/reference/memory/ranges_uninitialized_default_construct.md)
    - [`std::uninitialized_default_construct_n()`](/reference/memory/uninitialized_default_construct_n.md) / [`std::ranges::uninitialized_default_construct_n()`](/reference/memory/ranges_uninitialized_default_construct_n.md)
    - [`std::uninitialized_value_construct()`](/reference/memory/uninitialized_value_construct.md) / [`std::ranges::uninitialized_value_construct()`](/reference/memory/ranges_uninitialized_value_construct.md)
    - [`std::uninitialized_value_construct_n()`](/reference/memory/uninitialized_value_construct_n.md) / [`std::ranges::uninitialized_value_construct_n()`](/reference/memory/ranges_uninitialized_value_construct_n.md)
    - [`std::uninitialized_copy()`](/reference/memory/uninitialized_copy.md) / [`std::ranges::uninitialized_copy()`](/reference/memory/ranges_uninitialized_copy.md)
    - [`std::uninitialized_copy_n()`](/reference/memory/uninitialized_copy_n.md) / [`std::ranges::uninitialized_copy_n()`](/reference/memory/ranges_uninitialized_copy_n.md)
    - [`std::uninitialized_move()`](/reference/memory/uninitialized_move.md) / [`std::ranges::uninitialized_move()`](/reference/memory/ranges_uninitialized_move.md)
    - [`std::uninitialized_move_n()`](/reference/memory/uninitialized_move_n.md) / [`std::ranges::uninitialized_move_n()`](/reference/memory/ranges_uninitialized_move_n.md)
    - [`std::uninitialized_fill()`](/reference/memory/uninitialized_fill.md) / [`std::ranges::uninitialized_fill()`](/reference/memory/ranges_uninitialized_fill.md)
    - [`std::uninitialized_fill_n()`](/reference/memory/uninitialized_fill_n.md) / [`std::ranges::uninitialized_fill_n()`](/reference/memory/ranges_uninitialized_fill_n.md)
- Rangeアルゴリズムが完全型を要求しないようにするため、[`std::projected`](/reference/iterator/projected.md)の制約を緩和
- 以下のアルゴリズムに、値を波カッコ初期化で渡せるよう制約を追加
    - `std::erase()`
        - [`std::basic_string`](/reference/string/basic_string.md)版[`std::erase()`](/reference/string/basic_string/erase_free.md)
        - [`std::deque`](/reference/deque/deque.md)版[`std::erase()`](/reference/deque/deque/erase_free.md)
        - [`std::forward_list`](/reference/forward_list/forward_list.md)版[`std::erase()`](/reference/forward_list/forward_list/erase_free.md)
        - [`std::list`](/reference/list/list.md)版[`std::erase()`](/reference/list/list/erase_free.md)
        - [`std::vector`](/reference/vector/vector.md)版[`std::erase()`](/reference/vector/vector/erase_free.md)
    - [`std::find()`](/reference/algorithm/find.md)と[`std::ranges::find()`](/reference/algorithm/ranges_find.md)
    - [`std::ranges::find_last()`](/reference/algorithm/ranges_find_last.md)
    - [`std::count()`](/reference/algorithm/count.md)と[`std::ranges::count()`](/reference/algorithm/ranges_count.md)
    - [`std::search_n()`](/reference/algorithm/search_n.md)と[`std::ranges::search_n()`](/reference/algorithm/ranges_search_n.md)
    - [`std::replace()`](/reference/algorithm/replace.md)と[`std::ranges::replace()`](/reference/algorithm/replace.md)
    - [`std::replace_if()`](/reference/algorithm/replace_if.md)と[`std::ranges::replace_if()`](/reference/algorithm/replace_if.md)
    - [`std::ranges::replace_copy()`](/reference/algorithm/replace_copy.md)
    - [`std::replace_copy_if()`](/reference/algorithm/replace_copy_if.md)と[`std::ranges::replace_copy_if()`](/reference/algorithm/replace_copy_if.md)
    - [`std::fill()`](/reference/algorithm/fill.md)と[`std::ranges::fill()`](/reference/algorithm/ranges_fill.md)
    - [`std::fill_n()`](/reference/algorithm/fill_n.md)と[`std::ranges::fill_n()`](/reference/algorithm/ranges_fill_n.md)
    - [`std::remove()`](/reference/algorithm/remove.md)と[`std::ranges::remove()`](/reference/algorithm/ranges_remove.md)
    - [`std::remove_copy()`](/reference/algorithm/remove_copy.md)と[`std::ranges::remove_copy()`](/reference/algorithm/ranges_remove_copy.md)
    - [`std::lower_bound()`](/reference/algorithm/lower_bound.md)と[`std::ranges::lower_bound()`](/reference/algorithm/ranges_lower_bound.md)
    - [`std::upper_bound()`](/reference/algorithm/upper_bound.md)と[`std::ranges::upper_bound()`](/reference/algorithm/ranges_upper_bound.md)
    - [`std::equal_range()`](/reference/algorithm/equal_range.md)と[`std::ranges::equal_range()`](/reference/algorithm/ranges_equal_range.md)
    - [`std::binary_search()`](/reference/algorithm/binary_search.md)と[`std::ranges::binary_search()`](/reference/algorithm/ranges_binary_search.md)
    - [`std::ranges::fold_left()`](/reference/algorithm/ranges_fold_left.md)
    - [`std::ranges::fold_right()`](/reference/algorithm/ranges_fold_right.md)
    - [`std::ranges::contains()`](/reference/algorithm/ranges_contains.md)
    - [`std::uninitialized_fill()`](/reference/memory/uninitialized_fill.md)と[`std::ranges::uninitialized_fill()`](/reference/memory/ranges_uninitialized_fill.md)
    - [`std::uninitialized_fill_n()`](/reference/memory/uninitialized_fill_n.md)と[`std::ranges::uninitialized_fill_n()`](/reference/memory/ranges_uninitialized_fill_n.md)


### 関数オブジェクト
- 所有権を保持しない[`std::function`](/reference/functional/function.md)として、[`<functional>`](/reference/functional.md)に[`std::function_ref`](/reference/functional/function_ref.md)クラスを追加
- [`std::move_only_function`](/reference/functional/move_only_function.md)のコピー可能版として、[`<functional>`](/reference/functional.md)に[`std::copyable_function`](/reference/functional/copyable_function.md)クラスを追加
- [`std::bind_front()`](/reference/functional/bind_front.md)と[`std::bind_back()`](/reference/functional/bind_back.md)に、非型テンプレート引数として関数を指定するオーバーロードを追加
    - 関連して、非型テンプレート引数の関数オブジェクトを反転させられるよう、[`not_fn()`](/reference/functional/not_fn.md)に非型テンプレート引数版のオーバーロードを追加
- [`std::reference_wrapper`](/reference/functional/reference_wrapper.md)に、比較演算子[`==`](/reference/functional/reference_wrapper/op_equal.md)と[`<=>`](/reference/functional/reference_wrapper/op_compare_3way.md)を追加


### 文字列
- [`<charconv>`](/reference/charconv.md)の変換結果[`std::to_chars_result`](/reference/charconv/to_chars_result.md)と[`std::from_chars_result`](/reference/charconv/from_chars_result.md)に、変換が正しく完了したかを判定する`operator bool`を追加
- [`std::to_string()`](/reference/string/to_string.md)の仕様が`std::sprintf()`で説明されていたが、[`std::format()`](/reference/format/format.md)で定義するよう仕様を変更
- [`std::basic_istringstream`](/reference/sstream/basic_istringstream.md)および[`std::basic_ostringstream`](/reference/sstream/basic_ostringstream.md)のコンストラクタおよび`str()`メンバ関数に、[`std::basic_string_view`](/reference/string_view/basic_string_view.md)を受け取るオーバーロードを追加
- [`std::format()`](/reference/format/format.md)に、以下の改善を導入
    - ポインタ出力のサポートを追加
    - 幅と精度を動的に指定した場合でも型の検証がコンパイル時に行われるよう仕様を見直し
    - コンパイル時の書式文字列だけでなく、実行時の書式文字列を渡せるよう仕様修正
    - 非ロケール版を`constexpr`に対応
- [`std::to_string()`](/reference/string/to_string.md)と[`std::to_wstring()`](/reference/string/to_wstring.md)の整数オーバーロードが`constexpr`に対応
- [`std::basic_string`](/reference/string/basic_string.md)クラスと[`std::basic_string_view`](/reference/string_view/basic_string_view.md)クラスに、部分文字列を[`std::basic_string_view`](/reference/string_view/basic_string_view.md)として取得するメンバ関数`subview()`を追加
- [`std::basic_string`](/reference/string/basic_string.md)と[`std::basic_string_view`](/reference/string_view/basic_string_view.md)を[`std::basic_string`](/reference/string/basic_string.md)として連結させる`operator+`を追加


### ファイル
- ファイルのネイティブハンドルを取得できるよう、[`std::basic_filebuf`](/reference/fstream/basic_filebuf.md)、[`std::basic_ifstream`](/reference/fstream/basic_ifstream.md)、[`std::basic_ofstream`](/reference/fstream/basic_ofstream.md)、[`std::basic_fstream`](/reference/fstream/basic_fstream.md)クラスに、以下のメンバを追加
    - `native_handle_type`型
    - `native_handle()`
- [`std::filesystem::path`](/reference/filesystem/path.md)クラスに、文字列フォーマットのサポートを追加
- [`std::filesystem::path`](/reference/filesystem/path.md)クラスに、出力用の文字列を取得するための、以下のメンバ関数を追加
    - [`display_string()`](/reference/filesystem/path/display_string.md)
    - [`native_encoded_string()`](/reference/filesystem/path/native_encoded_string.md)
    - [`generic_display_string()`](/reference/filesystem/path/generic_display_string.md)
    - [`generic_native_encoded_string()`](/reference/filesystem/path/generic_native_encoded_string.md)


### 入出力
- [`std::print()`](/reference/print/print.md)と[`std::println()`](/reference/print/println.md)に、ロックを取得せず高速に書き出す最適化を許可
- [`std::println()`](/reference/print/println.md)に、改行のみを出力するオーバーロードを追加
- [`std::print()`](/reference/print/print.md)と[`std::println()`](/reference/print/println.md)をより高速にできる最適化が可能か判定する[`std::enable_nonlocking_formatter_optimization`](/reference/format/enable_nonlocking_formatter_optimization.md)を追加
- [`std::basic_istream`](/reference/istream/basic_istream.md)`::`[`ignore()`](/reference/istream/basic_istream/ignore.md)メンバ関数に、区切り文字として`char`型をとるオーバーロードを追加


### 並行・並列・非同期処理
- [`<execution>`](/reference/execution.md)に汎用的な非同期実行を管理するフレームワークを追加
- [`std::atomic`](/reference/atomic/atomic.md)オブジェクトに対する2つの値の最大値・最小値を取得する関数として、以下を追加
    - メンバ関数
        - [`fetch_max()`](/reference/atomic/atomic/fetch_max.md)
        - [`fetch_min()`](/reference/atomic/atomic/fetch_min.md)
        - [`fetch_fmaximum()`](/reference/atomic/atomic/fetch_fmaximum.md) (浮動小数点数用)
        - [`fetch_fminimum()`](/reference/atomic/atomic/fetch_fminimum.md) (浮動小数点数用)
        - [`fetch_fmaximum_num()`](/reference/atomic/atomic/fetch_fmaximum_num.md) (浮動小数点数用)
        - [`fetch_fminimum_num()`](/reference/atomic/atomic/fetch_fminimum_num.md) (浮動小数点数用)
    - 非メンバ関数として
        - [`std::atomic_fetch_max()`](/reference/atomic/atomic_fetch_max.md)
        - [`std::atomic_fetch_max_explicit()`](/reference/atomic/atomic_fetch_max_explicit.md)
        - [`std::atomic_fetch_min()`](/reference/atomic/atomic_fetch_min.md)
        - [`std::atomic_fetch_min_explicit()`](/reference/atomic/atomic_fetch_min_explicit.md)
- [`std::atomic`](/reference/atomic/atomic.md)クラスと[`std::atomic_ref`](/reference/atomic/atomic_ref.md)クラスに、現在の値を読み込まず (fetchせず) に加算などをする高速な縮約用の操作として、以下を追加
    - メンバ関数
        - [`store_add()`](/reference/atomic/atomic/store_add.md)
        - [`store_sub()`](/reference/atomic/atomic/store_sub.md)
        - [`store_and()`](/reference/atomic/atomic/store_and.md)
        - [`store_or()`](/reference/atomic/atomic/store_or.md)
        - [`store_xor()`](/reference/atomic/atomic/store_xor.md)
        - [`store_max()`](/reference/atomic/atomic/store_max.md)
        - [`store_min()`](/reference/atomic/atomic/store_min.md)
        - [`store_fmaximum()`](/reference/atomic/atomic/store_fmaximum.md) (浮動小数点数用)
        - [`store_fminimum()`](/reference/atomic/atomic/store_fminimum.md) (浮動小数点数用)
        - [`store_fmaximum_num()`](/reference/atomic/atomic/store_fmaximum_num.md) (浮動小数点数用)
        - [`store_fminimum_num()`](/reference/atomic/atomic/store_fminimum_num.md) (浮動小数点数用)
    - 非メンバ関数
        - [`std::atomic_store_add()`](/reference/atomic/atomic_store_add.md)
        - [`std::atomic_store_add_explicit()`](/reference/atomic/atomic_store_add_explicit.md)
        - [`std::atomic_store_sub()`](/reference/atomic/atomic_store_sub.md)
        - [`std::atomic_store_sub_explicit()`](/reference/atomic/atomic_store_sub_explicit.md)
        - [`std::atomic_store_and()`](/reference/atomic/atomic_store_and.md)
        - [`std::atomic_store_and_explicit()`](/reference/atomic/atomic_store_and_explicit.md)
        - [`std::atomic_store_or()`](/reference/atomic/atomic_store_or.md)
        - [`std::atomic_store_or_explicit()`](/reference/atomic/atomic_store_or_explicit.md)
        - [`std::atomic_store_xor()`](/reference/atomic/atomic_store_xor.md)
        - [`std::atomic_store_xor_explicit()`](/reference/atomic/atomic_store_xor_explicit.md)
        - [`std::atomic_store_max()`](/reference/atomic/atomic_store_max.md)
        - [`std::atomic_store_max_explicit()`](/reference/atomic/atomic_store_max_explicit.md)
        - [`std::atomic_store_min()`](/reference/atomic/atomic_store_min.md)
        - [`std::atomic_store_min_explicit()`](/reference/atomic/atomic_store_min_explicit.md)
- [`std::atomic_ref`](/reference/atomic/atomic_ref.md)クラスに、参照するオブジェクトのアドレスを取得する[`address()`](/reference/atomic/atomic_ref/address.md)メンバ関数を追加
- [`std::atomic`](/reference/atomic/atomic.md)クラスのテンプレートパラメータとしてCV修飾された型を禁止
- [`std::atomic_ref`](/reference/atomic/atomic_ref.md)クラスのテンプレートパラメータとして、CV修飾された型を受け取れるようにした (内部でCV修飾が外される)
- [`<atomic>`](/reference/atomic.md)ライブラリのアトミック操作を`constexpr`対応


### スマートポインタ・メモリ関連
- 動的確保したオブジェクトに値の意味論をもたせてディープコピーさせるユーティリティクラスとして、[`<memory>`](/reference/memory.md)に[`std::indirect`](/reference/memory/indirect.md)クラスと[`std::polymorphic`](/reference/memory/polymorphic.md)クラスを追加
- [`std::weak_ptr`](/reference/memory/weak_ptr.md)を非順序連想コンテナのキーとして使用できるよう、[`<memory>`](/reference/memory.md)に所有権ベースのハッシュ値を取得する関数オブジェクト[`std::owner_hash`](/reference/memory/owner_hash.md)、および所有権ベースの等値比較を行う関数オブジェクト[`std::owner_equal`](/reference/memory/owner_equal.md)を追加
    - 関連して、[`std::shared_ptr`](/reference/memory/shared_ptr.md)クラスと[`std::weak_ptr`](/reference/memory/weak_ptr.md)クラスのメンバ関数として、`owner_hash()`と`owner_equal()`を追加
- [`std::shared_ptr`](/reference/memory/shared_ptr.md)クラスとその関連機能を`constexpr`対応


### 日付・時間
- [`<chrono>`](/reference/chrono.md)の以下のクラスに、ハッシュ値サポートとして[`std::hash`](/reference/functional/hash.md)の特殊化を追加
    - [`std::chrono::duration`](/reference/chrono/duration.md)
    - [`std::chrono::time_point`](/reference/chrono/time_point.md)
    - [`std::chrono::day`](/reference/chrono/day.md)
    - [`std::chrono::month`](/reference/chrono/month.md)
    - [`std::chrono::year`](/reference/chrono/year.md)
    - [`std::chrono::weekday`](/reference/chrono/weekday.md)
    - [`std::chrono::weekday_indexed`](/reference/chrono/weekday_indexed.md)
    - [`std::chrono::weekday_last`](/reference/chrono/weekday_last.md)
    - [`std::chrono::month_day`](/reference/chrono/month_day.md)
    - [`std::chrono::month_day_last`](/reference/chrono/month_day_last.md)
    - [`std::chrono::month_weekday`](/reference/chrono/month_weekday.md)
    - [`std::chrono::month_weekday_last`](/reference/chrono/month_weekday_last.md)
    - [`std::chrono::year_month`](/reference/chrono/year_month.md)
    - [`std::chrono::year_month_day`](/reference/chrono/year_month_day.md)
    - [`std::chrono::year_month_day_last`](/reference/chrono/year_month_day_last.md)
    - [`std::chrono::year_month_weekday`](/reference/chrono/year_month_weekday.md)
    - [`std::chrono::year_month_weekday_last`](/reference/chrono/year_month_weekday_last.md)
    - [`std::chrono::zoned_time`](/reference/chrono/zoned_time.md)
    - [`std::chrono::leap_second`](/reference/chrono/leap_second.md)


### 数値
- [`<cmath>`](/reference/cmath.md)に、浮動小数点数の最大値・最小値を求める以下の関数を追加
    - [`std::fmaximum()`](/reference/cmath/fmaximum.md) (-0.0と+0.0では+0.0を返し、NaNと数値ではNaNを返す)
    - [`std::fmaximum_num()`](/reference/cmath/fmaximum_num.md) (-0.0と+0.0では+0.0を返し、NaNと数値では数値を返す)
    - [`std::fminimum()`](/reference/cmath/fminimum.md) (-0.0と+0.0では-0.0を返し、NaNと数値ではNaNを返す)
    - [`std::fminimum_num()`](/reference/cmath/fminimum_num.md) (-0.0と+0.0では-0.0を返し、NaNと数値では数値を返す)
- [`<numeric>`](/reference/numeric.md)に、飽和演算 (Saturation Arithmetic) として、型の表現可能な範囲で演算を行う以下の関数を追加
    - [`std::saturating_add()`](/reference/numeric/saturating_add.md)
    - [`std::saturating_sub()`](/reference/numeric/saturating_sub.md)
    - [`std::saturating_mul()`](/reference/numeric/saturating_mul.md)
    - [`std::saturating_div()`](/reference/numeric/saturating_div.md)
    - [`std::saturating_cast()`](/reference/numeric/saturating_cast.md)
- [`std::complex`](/reference/complex/complex.md)を構造化束縛や、将来のパターンマッチで使用できるようタプルインタフェースの特殊化を追加
- [`<random>`](/reference/random.md)の範囲`[0, 1)`の乱数を生成する[`std::generate_canonical()`](/reference/random/generate_canonical.md)を、望ましい統計的性質を保証するようアルゴリズムと制約を変更
- [`<random>`](/reference/random.md)に、乱数列を生成する[`std::ranges::generate_random()`](/reference/random/generate_random.md)関数を追加
- [`<random>`](/reference/random.md)に、乱数生成器は並列シミュレーションに効果的なカウンターベースのPhilox乱数生成器として、[`std::philox_engine`](/reference/random/philox_engine.md)クラス、およびその別名である[`std::philox4x32`](/reference/random/philox4x32.md)と[`std::philox4x64`](/reference/random/philox4x64.md)を追加
- [`<random>`](/reference/random.md)の乱数生成器に`signed char`と`unsigned char`のサポートを追加
- [`<cmath>`](/reference/cmath.md)の以下の関数を、`constexpr`に対応 (特殊関数と、グローバルの丸めモードに依存する丸め関数以外の全て)
    - [`std::cos()`](/reference/cmath/cos.md)
    - [`std::sin()`](/reference/cmath/sin.md)
    - [`std::tan()`](/reference/cmath/tan.md)
    - [`std::cosh()`](/reference/cmath/cosh.md)
    - [`std::sinh()`](/reference/cmath/sinh.md)
    - [`std::tanh()`](/reference/cmath/tanh.md)
    - [`std::acos()`](/reference/cmath/acos.md)
    - [`std::asin()`](/reference/cmath/asin.md)
    - [`std::atan()`](/reference/cmath/atan.md)
    - [`std::atan2()`](/reference/cmath/atan2.md)
    - [`std::acosh()`](/reference/cmath/acosh.md)
    - [`std::asinh()`](/reference/cmath/asinh.md)
    - [`std::atanh()`](/reference/cmath/atanh.md)
    - [`std::exp()`](/reference/cmath/exp.md)
    - [`std::exp2()`](/reference/cmath/exp2.md)
    - [`std::expm1()`](/reference/cmath/expm1.md)
    - [`std::log()`](/reference/cmath/log.md)
    - [`std::log10()`](/reference/cmath/log10.md)
    - [`std::log1p()`](/reference/cmath/log1p.md)
    - [`std::log2()`](/reference/cmath/log2.md)
    - [`std::pow()`](/reference/cmath/pow.md)
    - [`std::sqrt()`](/reference/cmath/sqrt.md)
    - [`std::cbrt()`](/reference/cmath/cbrt.md)
    - [`std::hypot()`](/reference/cmath/hypot.md)
    - [`std::erf()`](/reference/cmath/erf.md)
    - [`std::erfc()`](/reference/cmath/erfc.md)
    - [`std::lgamma()`](/reference/cmath/lgamma.md)
    - [`std::tgamma()`](/reference/cmath/tgamma.md)
- [`<complex>`](/reference/complex.md)の以下の関数を、`constexpr`に対応 (すべて)
    - [`std::abs()`](/reference/complex/complex/abs.md)
    - [`std::arg()`](/reference/complex/complex/arg.md)
    - [`std::proj()`](/reference/complex/complex/proj.md)
    - [`std::polar()`](/reference/complex/complex/polar.md)
    - [`std::cos()`](/reference/complex/complex/cos.md)
    - [`std::sin()`](/reference/complex/complex/sin.md)
    - [`std::tan()`](/reference/complex/complex/tan.md)
    - [`std::cosh()`](/reference/complex/complex/cosh.md)
    - [`std::sinh()`](/reference/complex/complex/sinh.md)
    - [`std::tanh()`](/reference/complex/complex/tanh.md)
    - [`std::acos()`](/reference/complex/complex/acos.md)
    - [`std::asin()`](/reference/complex/complex/asin.md)
    - [`std::atan()`](/reference/complex/complex/atan.md)
    - [`std::acosh()`](/reference/complex/complex/acosh.md)
    - [`std::asinh()`](/reference/complex/complex/asinh.md)
    - [`std::atanh()`](/reference/complex/complex/atanh.md)
    - [`std::exp()`](/reference/complex/complex/exp.md)
    - [`std::log()`](/reference/complex/complex/log.md)
    - [`std::log10()`](/reference/complex/complex/log10.md)
    - [`std::pow()`](/reference/complex/complex/pow.md)
    - [`std::sqrt()`](/reference/complex/complex/sqrt.md)
    - [`std::norm()`](/reference/complex/complex/norm.md) (算術型オーバーロード)
    - [`std::conj()`](/reference/complex/complex/conj.md) (算術型オーバーロード)
    - [`std::imag()`](/reference/complex/complex/imag_free.md) (算術型オーバーロード)
    - [`std::real()`](/reference/complex/complex/real_free.md) (算術型オーバーロード)


### ユーティリティ
- [`std::variant`](/reference/variant/variant.md)クラスに、メンバ関数版の[`visit()`](/reference/variant/variant/visit.md)を追加
- [`std::monostate`](/reference/variant/monostate.md)とその比較演算子、`hash`特殊化を、[`<variant>`](/reference/variant.md)ヘッダに加えて[`<utility>`](/reference/utility.md)ヘッダでも使用できるようにした
- [`std::optional`](/reference/optional/optional.md)クラスに、0もしくは1要素のRangeとして扱えるようにするための拡張として、イテレータインタフェースを追加
    - `iterator`型
    - `const_iterator`型
    - [`begin()`](/reference/optional/optional/begin.md)メンバ関数
    - [`end()`](/reference/optional/optional/end.md)メンバ関数
- [`std::optional`](/reference/optional/optional.md)に、参照を保持するための`T&`の部分特殊化を追加
- [`std::apply`](/reference/tuple/apply.md)の戻り値型推論をやめて、戻り値型用の[`std::apply_result`](/reference/type_traits/apply_result.md)クラスを追加し、関連する以下の機能を追加
    - [`std::is_applicable`](/reference/type_traits/is_applicable.md)型特性
    - [`std::is_nothrow_applicable`](/reference/type_traits/is_nothrow_applicable.md)型特性
- [`std::ignore`](/reference/tuple/ignore.md)をファーストクラス・オブジェクトとして型を詳細に定義
- [`std::bitset`](/reference/bitset/bitset.md)に、[`std::basic_string_view`](/reference/string_view/basic_string_view.md)を受け取るコンストラクタを追加
- [`<ratio>`](/reference/ratio.md)に、新たなSI接頭辞として、以下を追加
    - [`ronna`](/reference/ratio/si_prefix.md) (10<sup>27</sup>)
    - [`ronto`](/reference/ratio/si_prefix.md) (10<sup>−27</sup>)
    - [`quetta`](/reference/ratio/si_prefix.md) (10<sup>30</sup>)
    - [`quecto`](/reference/ratio/si_prefix.md) (10<sup>−30</sup>)
- 定数式での例外送出が許可されることにともない、以下を`constexpr`化
    - [`<exception>`](/reference/exception.md)ヘッダの以下の機能
        - [`std::exception`](/reference/exception/exception.md)クラスの全メンバ関数
        - [`std::bad_exception`](/reference/exception/bad_exception.md)クラスの`what()`メンバ関数
        - [`std::rethrow_exception()`](/reference/exception/rethrow_exception.md)関数
        - [`std::make_exception_ptr()`](/reference/exception/make_exception_ptr.md)関数
    - [`<new>`](/reference/new.md)ヘッダの以下の機能
        - [`std::bad_alloc`](/reference/new/bad_alloc.md)クラスの`what()`メンバ関数
        - [`std::bad_array_new_length`](/reference/new/bad_array_new_length.md)クラスの`what()`メンバ関数
    - [`<typeinfo>`](/reference/typeinfo.md)ヘッダの以下の機能
        - [`std::bad_cast`](/reference/typeinfo/bad_cast.md)クラスの`what()`メンバ関数
        - [`std::bad_typeid`](/reference/typeinfo/bad_typeid.md)クラスの`what()`メンバ関数
    - [`<stdexcept>`](/reference/stdexcept.md)ヘッダの以下の機能
        - [`std::domain_error`](/reference/stdexcept/domain_error.md)
        - [`std::invalid_argument`](/reference/stdexcept/invalid_argument.md)
        - [`std::length_error`](/reference/stdexcept/length_error.md)
        - [`std::logic_error`](/reference/stdexcept/logic_error.md)
        - [`std::out_of_range`](/reference/stdexcept/out_of_range.md)
        - [`std::runtime_error`](/reference/stdexcept/runtime_error.md)
        - [`std::range_error`](/reference/stdexcept/range_error.md)
        - [`std::overflow_error`](/reference/stdexcept/overflow_error.md)
        - [`std::underflow_error`](/reference/stdexcept/underflow_error.md)
    - [`<expected>`](/reference/expected.md)ヘッダの以下の機能
        - [`std::bad_expected_access`](/reference/expected/bad_expected_access.md)
    - [`<optional>`](/reference/optional.md)ヘッダの以下の機能
        - [`std::bad_optional_access`](/reference/optional/bad_optional_access.md)
    - [`<variant>`](/reference/variant.md)ヘッダの以下の機能
        - [`std::bad_variant_access`](/reference/variant/bad_variant_access.md)
    - [`<format>`](/reference/format.md)ヘッダの以下の機能
        - [`std::format_error`](/reference/format/format_error.md)
- [`<memory>`](/reference/memory.md)に、ポインタのアライメントを判定する[`std::is_sufficiently_aligned()`](/reference/memory/is_sufficiently_aligned.md)関数を追加。
- [`<utility>`](/reference/utility.md)に、タイムトラベル最適化を抑止するための観測可能ポイントとして[`std::observable_checkpoint()`](/reference/utility/observable_checkpoint.md)を追加
- [`std::exception_ptr`](/reference/exception/exception_ptr.md)を指定した例外型にキャストする[`std::exception_ptr_cast()`](/reference/exception/exception_ptr_cast.md)関数を追加
- [`<compare>`](/reference/compare.md)に、型の順序を取得する[`std::type_order`](/reference/compare/type_order.md)クラスを追加
- [`<utility>`](/reference/utility.md)に、定数を型として包むことで、関数の引数として渡しても定数式として扱えるようにする定数ラッパー[`std::constant_wrapper`](/reference/utility/constant_wrapper.md)クラスと、それを簡潔に生成する変数テンプレート[`std::cw`](/reference/utility/constant_wrapper.md)を追加


### デバッグ
- [`assert`](/reference/cassert/assert.md)マクロの引数としてカンマを含む式を指定できるよう、可変引数化


### 型特性
- [`<type_traits>`](/reference/type_traits.md)に、共用体の指定されたメンバがアクティブかを定数式で判定するための関数として[`std::is_within_lifetime()`](/reference/type_traits/is_within_lifetime.md)を追加
- [`<type_traits>`](/reference/type_traits.md)に、仮想継承の関係を判定する[`std::is_virtual_base_of`](/reference/type_traits/is_virtual_base_of.md)を追加
- [`std::integer_sequence`](/reference/utility/integer_sequence.md)クラスを[構造化束縛](/lang/cpp17/structured_bindings.md)と[template for文](/lang/cpp26/expansion_statements.md)で使用できるようにするため、タプルインタフェースの特殊化を追加


### 制約
- 間接実行に関連する制約から、共通参照の要件を削除
    - [`std::indirectly_unary_invocable`](/reference/iterator/indirectly_unary_invocable.md)
    - [`std::indirectly_regular_unary_invocable`](/reference/iterator/indirectly_unary_invocable.md)
    - [`std::indirect_unary_predicate`](/reference/iterator/indirect_unary_predicate.md)
    - [`std::indirect_binary_predicate`](/reference/iterator/indirect_binary_predicate.md)
    - [`std::indirect_equivalence_relation`](/reference/iterator/indirect_equivalence_relation.md)
    - [`std::indirect_strict_weak_order`](/reference/iterator/indirect_strict_weak_order.md)


### 機能の非推奨化
- [`<type_traits>`](/reference/type_traits.md)の[`std::is_trivial`](/reference/type_traits/is_trivial.md)を非推奨化
    - これは[`std::is_trivially_copyable`](/reference/type_traits/is_trivially_copyable.md)と[`std::is_trivially_default_constructible`](/reference/type_traits/is_trivially_default_constructible.md)の2つが合わさったものであるが、それらは異なる状況で必要になるものであった
- [`std::memory_order::consume`](/reference/atomic/memory_order.md)と、それに関連して[`std::kill_dependency()`](/reference/atomic/kill_dependency.md)を非推奨化し、[`[[carries_dependency]]`](/lang/cpp11/attributes.md)属性を削除
- [`std::filesystem::path`](/reference/filesystem/path.md)クラスの、以下の非テンプレート版メンバ関数を非推奨化
    - [`string()`](/reference/filesystem/path/string.md)
    - [`generic_string()`](/reference/filesystem/path/generic_string.md)
    - これらはOS依存のパス名エンコーディングへ変換するため、[iostream](/reference/iostream.md)・[`std::format()`](/reference/format/format.md)・[`std::print()`](/reference/print/print.md)を含むほぼすべての標準のテキスト処理・入出力機能と互換性がなく、文字化けやデータ損失の原因になりやすい
    - レガシーなシステムAPIにパスを渡す用途では、ネイティブエンコーディングへの変換であることを明確にした[`native_encoded_string()`](/reference/filesystem/path/native_encoded_string.md)・[`generic_native_encoded_string()`](/reference/filesystem/path/generic_native_encoded_string.md)を使用する
    - 表示・フォーマットの用途では、[`display_string()`](/reference/filesystem/path/display_string.md)・[`generic_display_string()`](/reference/filesystem/path/generic_display_string.md)、もしくは[`std::format()`](/reference/format/format.md)・[`std::print()`](/reference/print/print.md)を使用する


### 非推奨の取り消し
- [`std::polymorphic_allocator`](/reference/memory_resource/polymorphic_allocator.md)`::`[`destroy()`](/reference/memory_resource/polymorphic_allocator/destroy.md)の非推奨を取り消し


### 機能の削除
- C++98から非推奨となっていた`<strstream>`ライブラリを削除
- C++17から非推奨となっていたUnicode変換ライブラリ[`<codecvt>`](/reference/codecvt.md)と、[`std::wstring_convert`](/reference/locale/wstring_convert.md)クラス、[`std::wbuffer_convert`](/reference/locale/wbuffer_convert.md)クラスを削除
- C++20から非推奨となっていた、[`std::basic_string`](/reference/string/basic_string.md)`::`[`reserve()`](/reference/string/basic_string/reserve.md)のパラメータなしのオーバーロードを削除
- C++20から非推奨となっていた[`std::shared_ptr`](/reference/memory/shared_ptr.md)に対する、以下の古いアトミック操作関数のオーバーロードを削除
    - [`std::atomic_is_lock_free`](/reference/memory/shared_ptr/atomic_is_lock_free.md)
    - [`std::atomic_load`](/reference/memory/shared_ptr/atomic_load.md)
    - [`std::atomic_load_explicit`](/reference/memory/shared_ptr/atomic_load_explicit.md)
    - [`std::atomic_store`](/reference/memory/shared_ptr/atomic_store.md)
    - [`std::atomic_store_explicit`](/reference/memory/shared_ptr/atomic_store_explicit.md)
    - [`std::atomic_exchange`](/reference/memory/shared_ptr/atomic_exchange.md)
    - [`std::atomic_exchange_explicit`](/reference/memory/shared_ptr/atomic_exchange_explicit.md)
    - [`std::atomic_compare_exchange_weak`](/reference/memory/shared_ptr/atomic_compare_exchange_weak.md)
    - [`std::atomic_compare_exchange_strong`](/reference/memory/shared_ptr/atomic_compare_exchange_strong.md)
    - [`std::atomic_compare_exchange_weak_explicit`](/reference/memory/shared_ptr/atomic_compare_exchange_weak_explicit.md)
    - [`std::atomic_compare_exchange_strong_explicit`](/reference/memory/shared_ptr/atomic_compare_exchange_strong_explicit.md)
- C++23から非推奨となっていた、[`std::allocator`](/reference/memory/allocator.md)のメンバ型`is_always_equal`を削除


## 取り決め
- C言語の参照をC17からC23に更新。これにともない、Cライブラリ由来のヘッダに以下の変更が入った
    - [`<cstdlib>`](/reference/cstdlib.md): [`free_sized()`](/reference/cstdlib/free_sized.md)・[`free_aligned_sized()`](/reference/cstdlib/free_aligned_sized.md)・[`memalignment()`](/reference/cstdlib/memalignment.md)・[`strfromf()`](/reference/cstdlib/strfromf.md)・[`strfromd()`](/reference/cstdlib/strfromd.md)・[`strfroml()`](/reference/cstdlib/strfroml.md)を追加。[`bsearch()`](/reference/cstdlib/bsearch.md)に`const`版オーバーロードを追加。[`realloc()`](/reference/cstdlib/realloc.md)にサイズ`0`を渡した場合がエラー性動作となった
    - [`<ctime>`](/reference/ctime.md): [`timespec_getres()`](/reference/ctime/timespec_getres.md)・`timegm()`・`gmtime_r()`・`localtime_r()`と、`TIME_MONOTONIC`・`TIME_ACTIVE`・`TIME_THREAD_ACTIVE`・`__STDC_VERSION_TIME_H__`を追加。`asctime()`・`ctime()`を非推奨化
    - [`<cmath>`](/reference/cmath.md): [`nextup()`](/reference/cmath/nextup.md)・[`nextdown()`](/reference/cmath/nextdown.md)を追加
    - [`<cstdio>`](/reference/cstdio.md): `_PRINTF_NAN_LEN_MAX`・`__STDC_VERSION_STDIO_H__`を追加
    - [`<cinttypes>`](/reference/cinttypes.md): 2進数用の書式指定マクロ (`PRIb`*N*・`SCNb`*N*等) と`__STDC_VERSION_INTTYPES_H__`を追加
    - [`<cfloat>`](/reference/cfloat.md): [`INFINITY`](/reference/cmath/infinity.md)・[`NAN`](/reference/cmath/nan.md)・[`FLT_SNAN`](/reference/cfloat/flt_snan.md)・[`DBL_SNAN`](/reference/cfloat/dbl_snan.md)・[`LDBL_SNAN`](/reference/cfloat/ldbl_snan.md)・`__STDC_VERSION_FLOAT_H__`を追加。[`DECIMAL_DIG`](/reference/cfloat/decimal_dig.md)を非推奨化し、[`FLT_HAS_SUBNORM`](/reference/cfloat/flt_has_subnorm.md)・[`DBL_HAS_SUBNORM`](/reference/cfloat/dbl_has_subnorm.md)・[`LDBL_HAS_SUBNORM`](/reference/cfloat/ldbl_has_subnorm.md)を廃止予定 (obsolescent) とした
    - [`<climits>`](/reference/climits.md): 各整数型の幅 (ビット数) を表す[`BOOL_WIDTH`](/reference/climits/bool_width.md)等のマクロを追加
    - [`<cstdint>`](/reference/cstdint.md): 各整数型の幅 (ビット数) を表す[`INT8_WIDTH`](/reference/cstdint/int8_width.md)等のマクロと、`__STDC_VERSION_STDINT_H__`を追加
    - [`<cstring>`](/reference/cstring.md): `memccpy()`・`strdup()`・`strndup()`・`memset_explicit()`を追加
    - [`<cuchar>`](/reference/cuchar.md): `mbrtoc8()`・`c8rtomb()`・`__STDC_VERSION_UCHAR_H__`を追加
    - [`<cstddef>`](/reference/cstddef.md): `unreachable`マクロおよび`__STDC_VERSION_STDDEF_H__`は定義しないことを明記
