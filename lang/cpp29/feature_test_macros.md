# 機能テストマクロ
* cpp29[meta cpp]

<!-- start lang caution -->

このページはC++29に採用された言語機能の変更を解説しています。

のちのC++規格でさらに変更される場合があるため[関連項目](#relative-page)を参照してください。

<!-- last lang caution -->

## 概要

### 言語

| マクロ名 | 値 | 機能 |
|----------|----|------|
|`__cpp_0o_octals`|`202611L`|[8進数リテラルに`0o`接頭辞を追加](octal_literals_with_0o_prefix.md)|
|`__cpp_concepts`|`202606L`|[requires式の複合要件で条件付き`noexcept`指定を許可](conditional_noexcept_specifiers_in_compound_requirements.md)|
|`__cpp_consteval`|`202606L`|[consteval-only型の規則をconsteval-only値の規則へ置き換え](consteval-only_values.md)|
|`__cpp_contracts`|`202612L`|[仮想関数への事前条件・事後条件の指定を許可](contracts_for_virtual_functions.md)|
|`__cpp_impl_coroutine`|`202606L`|[コルーチンのpromise型で`return_value`と`return_void`の両方の宣言を許可](return_value_and_return_void_are_not_mutually_exclusive.md)|
|`__cpp_designated_initializers`|`202606L`|[基底クラスのメンバ変数に対する指示付き初期化を許可](designated-initializers_for_base_classes.md)|
|`__cpp_named_character_escapes`|`202606L`|[名前付きユニバーサルキャラクタ名で使用できる別名を拡張](more_named_universal_character_escapes.md)|
|`__cpp_pack_indexing`|`202606L`|[テンプレートテンプレートパラメータのパックへのインデックスアクセスを許可](pack_indexing_for_template_names.md)|
|`__cpp_pp_embed`|`202606L`|[`#embed`に`offset`パラメータを追加](embed_offset_parameter.md)|


### ライブラリ

ライブラリの機能テストマクロは全て[`<version>`](/reference/version.md)でも提供される。

| マクロ名 | 値 | 機能 | ヘッダ |
|----------|----|------|--------|
|`__cpp_lib_bitops`|`202607L`|[`<bit>`](/reference/bit.md)に、ビット列を操作する[`std::bit_reverse()`](/reference/bit/bit_reverse.md)・[`std::bit_repeat()`](/reference/bit/bit_repeat.md)・[`std::bit_compress()`](/reference/bit/bit_compress.md)・[`std::bit_expand()`](/reference/bit/bit_expand.md)関数と、シフト量が負であってもビット幅以上であっても未定義動作にならないシフト[`std::shl()`](/reference/bit/shl.md)・[`std::shr()`](/reference/bit/shr.md)関数を追加|[`<bit>`](/reference/bit.md)|
|`__cpp_lib_clmul`|`202611L`|[`<numeric>`](/reference/numeric.md)に、キャリーなし乗算を行う[`std::clmul()`](/reference/numeric/clmul.md)・[`std::widening_clmul()`](/reference/numeric/widening_clmul.md)関数と[`std::wide_result`](/reference/numeric/wide_result.md)クラスを追加|[`<numeric>`](/reference/numeric.md)|
|`__cpp_lib_expected`|`202606L`|[`std::expected`](/reference/expected/expected.md)に、エラー値を保持しているかを判定する[`has_error()`](/reference/expected/expected/has_error.md)メンバ関数を追加|[`<expected>`](/reference/expected.md)|
|`__cpp_lib_hazard_pointer`|`202606L`|[`<hazard_pointer>`](/reference/hazard_pointer.md)に、複数のハザードポインタをまとめて構築・破棄する[`std::make_hazard_pointer_batch()`](/reference/hazard_pointer/make_hazard_pointer_batch.md)関数と[`std::clear_hazard_pointer_batch()`](/reference/hazard_pointer/clear_hazard_pointer_batch.md)関数を追加|[`<hazard_pointer>`](/reference/hazard_pointer.md)|
|`__cpp_lib_map_lookup`|`202606L`|[`std::map`](/reference/map/map.md)・[`std::unordered_map`](/reference/unordered_map/unordered_map.md)・[`std::flat_map`](/reference/flat_map/flat_map.md)に、指定したキーを持つ要素を`optional`として取得する`lookup()`メンバ関数を追加|[`<map>`](/reference/map.md), [`<unordered_map>`](/reference/unordered_map.md), [`<flat_map>`](/reference/flat_map.md)|
|`__cpp_lib_mdspan_copy`|`202606L`|[`<mdspan>`](/reference/mdspan.md)に、多次元配列ビューをコピーする[`std::copy()`](/reference/mdspan/copy.md)と値を代入する[`std::fill()`](/reference/mdspan/fill.md)を追加|[`<mdspan>`](/reference/mdspan.md)|
|`__cpp_lib_optional`|`202611L`|[`std::optional`](/reference/optional/optional.md)クラスに、有効値へのポインタを取得する[`get_ptr()`](/reference/optional/optional/get_ptr.md)メンバ関数を追加|[`<optional>`](/reference/optional.md)|
|`__cpp_lib_pointer_tag_pair`|`202606L`|[`<memory>`](/reference/memory.md)に、ポインタの下位ビットへタグ値を格納する[`std::pointer_tag_pair`](/reference/memory/pointer_tag_pair.md)を追加|[`<memory>`](/reference/memory.md)|
|`__cpp_lib_simd`|`202606L`|[`<simd>`](/reference/simd.md)に、SIMDデータ用の連番を生成する[`std::simd::iota`](/reference/simd/iota.md)変数テンプレートなどを追加|[`<simd>`](/reference/simd.md)|
|`__cpp_lib_simd_bitops`|`202607L`|[`<simd>`](/reference/simd.md)に、ビット列を操作する[`bit_reverse()`](/reference/simd/bit_reverse.md)・[`bit_repeat()`](/reference/simd/bit_repeat.md)・[`bit_compress()`](/reference/simd/bit_compress.md)・[`bit_expand()`](/reference/simd/bit_expand.md)関数と、未定義動作にならないシフト[`shl()`](/reference/simd/shl.md)・[`shr()`](/reference/simd/shr.md)関数を追加|[`<simd>`](/reference/simd.md)|
|`__cpp_lib_simd_clmul`|`202611L`|[`<simd>`](/reference/simd.md)に、各要素をキャリーなし乗算する[`clmul()`](/reference/simd/clmul.md)関数を追加|[`<simd>`](/reference/simd.md)|
|`__cpp_lib_thread_attributes`|`202606L`|[`std::thread`](/reference/thread/thread.md)と[`std::jthread`](/reference/thread/jthread.md)に、スレッド名を設定する[`name_hint`](/reference/thread/thread/name_hint.md)とスタックサイズを設定する[`stack_size_hint`](/reference/thread/thread/stack_size_hint.md)のスレッド属性を追加|[`<thread>`](/reference/thread.md)|
|`__cpp_lib_to_chars`|`202606L`|[`std::to_chars()`](/reference/charconv/to_chars.md)の浮動小数点数に対する既定表現を、値の範囲によって固定小数表記と指数表記を選択するよう変更|[`<charconv>`](/reference/charconv.md)|
|`__cpp_lib_view_interface`|`202606L`|[`std::ranges::view_interface`](/reference/ranges/view_interface.md)に、範囲チェックをともなって要素へアクセスする[`at()`](/reference/ranges/view_interface/at.md)メンバ関数を追加|[`<ranges>`](/reference/ranges.md)|


## 参照

- [SD-FeatureTest: Feature-Test Macros and Policies - isocpp](https://isocpp.org/std/standing-documents/sd-6-sg10-feature-test-recommendations)
- [P3950R1 `return_value` & `return_void` Are Not Mutually Exclusive](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3950r1.pdf)
    - C++29で`__cpp_impl_coroutine`が`202606L`に更新された
- [P4101R1 Consteval-only Values for C++26](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4101r1.html)
    - C++29で`__cpp_consteval`が`202606L`に更新された
- [P3540R3 `#embed` offset parameter](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3540r3.html)
    - C++29で`__cpp_pp_embed`が`202606L`に更新された
- [P2287R6 Designated-initializers for Base Classes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p2287r6.html)
    - C++29で`__cpp_designated_initializers`が`202606L`に更新された
- [P3733R1 More named universal character escapes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3733r1.html)
    - C++29で`__cpp_named_character_escapes`が`202606L`に更新された
- [P3097R3 Contracts for C++: Virtual functions](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3097r3.pdf)
    - C++29で`__cpp_contracts`が`202612L`に更新された
    - この値は当初`202606L`とされたが、のちにC++26の`__cpp_contracts`が`202611L`へ更新されてC++26側の値のほうが大きくなってしまったため、それを上回る`202612L`へ振り直された（[N5071 Editors' Report](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/n5071.html)）
- [P3822R2 Conditional noexcept specifiers in compound requirements](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3822r2.html)
    - C++29で`__cpp_concepts`が`202606L`に更新された
- [P3670R4 Pack Indexing for Template Names](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3670r4.pdf)
    - C++29で`__cpp_pack_indexing`が`202606L`に更新された
- [P3798R1 The `unexpected` in `std::expected`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3798r1.html)
    - C++29で`__cpp_lib_expected`が`202606L`に更新された
- [P3428R4 Hazard Pointer Batches](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3428r4.pdf)
    - C++29で`__cpp_lib_hazard_pointer`が`202606L`に更新された
- [P3091R6 Better Lookups for `map`, `unordered_map`, and `flat_map`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3091r6.html)
    - C++29で`__cpp_lib_map_lookup`が追加された
- [P3242R4 Copy and fill for `mdspan`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3242r4.html)
    - C++29で`__cpp_lib_mdspan_copy`が追加された
- [P3125R6 constexpr pointer tagging](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3125r6.html)
    - C++29で`__cpp_lib_pointer_tag_pair`が追加された
- [P3319R6 Add an iota object for simd (and more)](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3319r6.pdf)
    - C++29で`__cpp_lib_simd`が`202606L`に更新された
- [P3772R2 std::simd overloads for bit permutations](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3772r2.html)
    - C++29で`__cpp_lib_simd_bitops`が追加された
- [P3793R2 Better shifting](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3793r2.html)
    - C++29で`__cpp_lib_bitops`が`202606L`に更新された
    - C++29で`__cpp_lib_simd_bitops`が追加された
- [P3104R6 Bit permutations](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3104r6.html)
    - C++29で`__cpp_lib_bitops`が`202607L`に更新された
- [P2019R9 Thread attributes](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p2019r9.pdf)
    - C++29で`__cpp_lib_thread_attributes`が追加された
- [P3505R4 Fix the default floating-point representation in `std::format`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3505r4.html)
    - C++29で`__cpp_lib_to_chars`が`202606L`に更新された
- [P3052R2 `view_interface::at()`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3052r2.html)
    - C++29で`__cpp_lib_view_interface`が追加された
- [P3642R8 Carry-less product: `std::clmul`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3642r8.html)
    - C++29で`__cpp_lib_clmul`と`__cpp_lib_simd_clmul`が追加された
- [P4189R0 `get()`ing the pointer from `optional`](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4189r0.html)
    - C++29で`__cpp_lib_optional`が`202611L`に更新された
- [P0085R5 Oo… adding a coherent character sequence to begin octal-literals](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p0085r5.html)
    - C++29で、8進数リテラルの接頭辞`0o`・`0O`が追加されたことにより、`__cpp_0o_octals`が追加された
