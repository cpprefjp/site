# はじめてのコントリビュート

本cpprefjpサイトは、GitHub Pagesのサービス上に構築されていますが、編集自体はGitHubリポジトリにあるMarkdown形式のプレーンテキストで行います。

cpprefjpサイトのGitHubリポジトリは、以下になります：

* [https://github.com/cpprefjp/site](https://github.com/cpprefjp/site)


また、cpprefjpサイト上に掲載する画像ファイルのようなリソースも、GitHubリポジトリで管理しています。

* [画像ファイルリポジトリ](https://github.com/cpprefjp/image)


## GitHubからcpprefjpサイトへの自動反映
GitHub上で記述したMarkdown(.md)形式のリファレンスは、GitHub Actionsによって自動的にHTMLに変換されて、cpprefjpサイトに反映されます。


### 反映間隔
cpprefjp/site へ push すると、すぐに反映されます。

毎日深夜0時ころに全ページの変換を行います。ページを追加したときのサイドバーの更新や、`GLOBAL_QUALIFY_LIST.txt`を編集した場合の適用は、そのときの変換で全ページに変更が適用されます。

日次の変換中にコミットした変更は、日次の変換がおわったあと (だいたい1時間30分〜2時間くらい) に自動で変換・反映されます。


### 自動デプロイ、自動テスト
本リポジトリでは、GitHub Actionsを使用して、自動デプロイと自動テストを行っています。

Pull Request 時にも自動テストと自動プレビュー生成を行います。

#### 自動デプロイ
buildアクションで、MarkdownからHTMLへの変換と、GitHub Pagesへのデプロイを行っています。

変換時になんらかのエラーが発生した場合には、GitHub Actionsが失敗します。その場合、手元で修正して再度git pushを行うことになります

変換エラーではなく、GitHub Pagesリポジトリへのgit pushに失敗した場合 (buildアクションの実行中に新たなコミットがgit pushされた場合など) には、そのbuildアクションに対してRe-run jobを実行し、再度変換を行ってください。


#### 自動テスト
- checkアクション
    - 禁止文字の検出 (detect forbidden characters)
        - ソフトハイフンやゼロ幅スペースなどの禁止された文字が使用されている場合に、エラーが発生する
    - 内部リンクの誤り検出 (inner link check)
        - サイト内のリンクが存在しない、または存在しているのに.nolinkを指定している場合にエラーが発生する
        - [GitHub Actionsの実行ログ](https://github.com/cpprefjp/site/actions/workflows/check.yml)で、どのページのどのリンクが不正かがわかるので、それを修正すること
    - コード修飾の誤り検出 (code qualify check)
        - コードブロック中のコードを修飾しているのに、その修飾対象がない場合に、エラーが発生する
        - [GitHub Actionsの実行ログ](https://github.com/cpprefjp/site/actions/workflows/check.yml)で、どのページのどのコード修飾が不正かがわかるので、それを修正すること
    - グローバル修飾リストの誤り検出 (global qualify check)
        - `GLOBAL_QUALIFY_LIST.txt`に登録されている識別子のうち、`PRIMARY_OVERLOAD_SPECIALIZATION_LIST.txt`に登録されているプライマリ宣言へのリンク以外が登録されている場合に、エラーが発生する
    - 所属ヘッダメタ情報の誤り検出 (meta header check)
        - `[meta header]`または`[meta module]`指定が誤っている（ディレクトリ階層と一致しない）場合に、エラーが発生する
        - 導入経緯は [PR#1204](https://github.com/cpprefjp/site/issues/1204) を参照
    - NGワードの検出 (ngword check)
        - 日本語入力環境における典型的な誤入力・誤変換をエラーとして検知する
        - 具体的な対象ワードリストは[ngword_check.py](https://github.com/cpprefjp/site/blob/master/.github/workflows/script/ngword_check.py)を参照
    - 用語の誤った使い方を検出 (defined word check)
        - 用語の許可した使い方、許可しない使い方を列挙し、許可した使い方以外の使われ方をエラーとして検出する
        - 具体的な用語、許可した使い方、許可しない使い方は、[defined_word_check.py](https://github.com/cpprefjp/site/blob/master/.github/workflows/script/defined_word_check.py)を参照
    - 表示崩れする書き方を検出 (display error check)
        - 箇条書きのインデントが4の倍数でない行をエラーとして検出する
- 外部リンク切れを検出 (outer link checkアクション)
    - 日本時間で日曜日の23:30に実行される
    - 外部リンクのページにアクセスできない (ページが消滅したか、一時的にアクセスできない、などの理由) 場合にエラーとなる
    - エラーが発生した場合は、本リポジトリにissueが発行される
    - ページが消滅した場合は、代替となるものがあれば差し替え、なければInternet Archiveに変更する
    - 一時的にアクセスできない場合は、時間を置いてアクセスできるようになったらissueを閉じる
    - 海外からのアクセス (GitHub Actions) を拒否しているページもあるため、そのようなページは個別にチェックから外す ([link_check.py](https://github.com/cpprefjp/site/blob/master/.github/workflows/script/link_check.py)の`IGNORE_LIST`に追加する)


### 自動反映ツール
自動反映ツールも、GitHub上で開発が進められています。

- [site_generator](https://github.com/cpprefjp/site_generator)

機能要望やpull request等がありましたら、こちらにお願いします。


## 編集権限を得るには
push権限を持っていない方は、pull requestで何らかの編集を行うところからはじめてください。タスクを引き取っていただける場合には、タスクのissueに「やります」とコメントを書いていただければ、担当をお渡しします。

本サイトに対してpull requestを提出していただければ、取り込んだあとに管理者から編集権限をお渡しします。

pull requestに慣れていない場合には、issueでの相談からはじめていただければと思います。

管理者からpush権限をお渡しする申請が届いた場合には、引き受けていただけると幸いです。


## Markdown形式による編集方法
cpprefjpサイトは、Markdown(.md)形式でリファレンスを記述します。

Markdownは、GitHubサービス上でドキュメントを記述するフォーマットとして広く使用されている形式です。

Markdownの記述方法をわかりやすく解説してくれているWebサイトは、すでに数多く存在しますので、詳細はそちらを参照してください。

ただし、cpprefjp特有の拡張構文もあります。
以下のページにまとめてあるので、そちらを参照して下さい。

- [cpprefjpでのMarkdown記法の制限と拡張](/start_editing/markdown_cpprefjp.md)

Markdown形式では、HTMLのタグも併用できますが、cpprefjpサイトでは積極的にはHTMLタグを使用しない方針で、許可されたタグのみ使用できます。できるだけ、Markdown形式でできる範囲内で解決するようにしてください。

ただし、注釈・出典を貼るためにHTMLタグを利用します。

- [cpprefjpにおける注釈・出典の貼り方](/start_editing/cite_note_ref.md)


新規リファレンスを書くにあたって、雛形ページを用意していますので、そちらをベースにして編集作業を行ってください。

- [言語機能の雛形](/start_editing/lang_template_page.md)
- [ヘッダファイルページの雛形](/start_editing/header_template_page.md)
- [モジュールページの雛形](/start_editing/module_template_page.md)
- [関数の雛形](/start_editing/function_template_page.md)
- [クラスの雛形](/start_editing/class_template_page.md)
- [型の別名の雛形](/start_editing/type-type_template_page.md)
- [コンセプトの雛形](/start_editing/concept_template_page.md)
- [名前付き要件の雛形](/start_editing/named_requirement_template_page.md)
- [比較演算子の雛形](/start_editing/comparison_operator_template_page.md)
- [CPOの雛形](/start_editing/cpo_template_page.md)
- [ガイドの雛形](/start_editing/guide_template_page.md)

また、リポジトリのトップディレクトリに`GLOBAL_QUALIFY_LIST.txt`というファイルがあります。サイト全体のコードブロックに対して適用したい識別子の修飾があれば、ここに列挙していきます。書き方は各雛形ページに書いてあるコードブロックの修飾と同じです。


## 初めての人は見ておいたほうがよいページ

- [処理系](/implementation.md) 処理系の正式な定義があります
- [進行状況](https://github.com/cpprefjp/site/wiki/progress) リファレンス作成の進行状況が確認できます
- [スタイル](/working_style.md) 作業を行う上でのスタイルの定義と、訳語があります


## その他、cpprefjpを編集するにあたってのドキュメント

- [ページファイル名の付け方](/start_editing/page_names.md)
- [乱数分布の図を作る方法](/start_editing/random_figure.md)
- [ディレクトリ構造](/start_editing/directory_structure.md)


## Pull Requestのレビューとマージ
push権限を持っている方は、Pull Requestのレビューとマージもぜひお願いします。

Pull Requestを送っていただいた方には、管理者から後ほどpush権限をお渡しします。権限の譲渡は管理者がする必要がありますが、レビューとマージは、ほかのpush権限保持者がしていただいてかまいません。

Pull Requestのレビューが滞っていた場合、Pull Requestの提出者の方は、cpprefjpのpush権限保持者に対して、個人的にレビューを依頼してもかまいません。push権限保持者がだれかは、以下のページから確認できます：

- [cpprefjp people](https://github.com/orgs/cpprefjp/people)
    - 権限保持者の確認に使用できます
- [cpprefjp contributors](https://github.com/cpprefjp/site/graphs/contributors)
    - 各人が本サイトにどれくらいコントリビュートしているかを確認できます

ただし可能な限り、レビュアーとの技術的な議論はPull Request上で行っていただけると助かります。これは、議論を記録として残すことが目的です。


## Git関係のルール
- コミットメッセージに厳密な書式は設けない
    - 人によっては「〜を修正」のように書き、またある人は「fix ...」のように書きます。コミットメッセージは修正内容がわかることが大事で、書式はそれほど重要ではないという考えです
    - また、本リポジトリが、英語の情報を元に日本語情報を提供する、という特性上、コミットメッセージが日本語と英語どちらであっても編集者が困ることはないはずですので、日本語か英語であれば、どちらで書いてもよいものとします
    - コミットメッセージの内容としては、とくに自分以外の人が書いた文章を編集する際には、コミットメッセージに「なぜそのように編集したのか」をできるだけ書いたほうがよいです。これは、経緯を振り返りやすくすることが目的です
- 強制プッシュ
    - `git push -f`や`git push --force`といったコマンドは、リポジトリの設定で、masterブランチに対してはできないようにしてあります。これは、masterブランチは壊してはならないという理由によるものです
    - masterブランチ以外には強制プッシュできますので、Pull Request用のトピックブランチのコミットを整理する、といった目的などで使用していただいて大丈夫です


## 求められる編集作業
### 誤字・脱字を修正する (難易度★)
本サイトは編集者が手入力で解説を書いているため、誤字・脱字はどうしても発生してしまいます。

誤字・脱字があったら、積極的に修正してください。


### 動作確認できたコンパイラバージョンを記載する (難易度★★)
本サイトのライブラリリファレンスでは、機能ごとに動作確認ができたコンパイラバージョンを記載しています。

各ページを書いた時点での動作確認できたコンパイラバージョンは記載していますが、その後の更新は十分に行えていません。

サンプルコードの下に以下のように動作確認できたコンパイラバージョンを記載する項目がありますので、「??」になっている項目がありましたら、動作確認して埋めていっていただきたいです。

```
## 処理系
### バージョン
- [Clang](/implementation.md#clang): ??
- [GCC](/implementation.md#gcc): 9, [mark noimpl], 10 [mark verified]
- [Visual C++](/implementation.md#visual_cpp): 2019 Update 1 [mark impl]
```

- mark noimpl : 未実装を表す絵文字
- mark impl : 動作確認はできていないけど、リリースノートやそれに類するドキュメントには実装済みと書かれていることを表す絵文字
- mark verified : 動作検証済み


バージョンの表記としては、とくにVisual C++は本サイト独自の表記法がありますので、以下のページを確認してください。

- [処理系](implementation.md)

対応バージョンは、動作確認できたコンパイラのうち、最小のバージョンを知りたいので、記載されているものより古いコンパイラバージョンで動作確認ができた場合は、記載されているバージョンを修正してください。

動作確認の方法としては、対象ページのサンプルコードを、お手元のコンパイラでコンパイル・実行し、出力が記載されているものと一致しているかを確認してください。

ただし、「出力例」のように記載されている場合、プラットフォームごとに出力が異なる可能性があります。その場合は仕様と実装を確認していただく必要があるかもしれません。

動作確認は、Webブラウザ上で行える場合があります。オンラインコンパイラとして、以下のサービスの使用も検討してください。

- [Wandbox](https://wandbox.org/)
- [Compiler Explorer](https://godbolt.org/)


### 関連項目を追加する  (難易度★★★)
各ページには、「`## 関連項目`」という見出し以下に本サイト内の関連ページを記載できます。

読者が関連する情報を追いやすいように、関連ページへのリンク追加をお願いしたいです。

関連項目としては、以下のようなものを記載します：

- 言語機能であれば、その機能への仕様変更・拡張など
- ライブラリであれば、
    - 組み合わせて使うことが多いもの
    - 特定のデータ構造に特化した関数と、汎用の関数
    - その機能の代わりに使用を検討したほうがよいもの

関連項目を書く場所については、各雛形ページを参照してください。

- [言語機能の雛形](/start_editing/lang_template_page.md)
- [ヘッダファイルページの雛形](/start_editing/header_template_page.md)
- [モジュールページの雛形](/start_editing/module_template_page.md)
- [関数の雛形](/start_editing/function_template_page.md)
- [クラスの雛形](/start_editing/class_template_page.md)
- [型の別名の雛形](/start_editing/type-type_template_page.md)
- [コンセプトの雛形](/start_editing/concept_template_page.md)
- [名前付き要件の雛形](/start_editing/named_requirement_template_page.md)
- [比較演算子の雛形](/start_editing/comparison_operator_template_page.md)
- [CPOの雛形](/start_editing/cpo_template_page.md)
- [ガイドの雛形](/start_editing/guide_template_page.md)


### サンプルコードを追加する (難易度★★★★)
本サイトは、すべての機能にひとつ以上のサンプルコードを付けることを大きな価値としています。

サンプルコードをひとつは (ほぼ) 必ず付けるようにしていますが、ユースケースをカバーできていない場合があります。

良質なサンプルコードを作ることはむずかしいですが、機能の有用性を説明する最小サンプルコードを書くことに慣れている方や挑戦したい方にお願いしたいです。

サンプルコードを追加する場合、以下の要件を満たすようお願いします：

1. 既存サンプルコードとは異なるユースケースや、異なる観点を与えるものであること
2. 標準の範囲内でその機能の有用性を説明しにくい場合を除き、プラットフォーム非依存であること
3. 十分に小さいこと


### 新仕様に対応する (難易度★★★★★★)
C++の規格書を読み慣れている方向けになります。

C++の新仕様やCWG/LWGのissueへの対応作業が多く求められます。対応がまだ行われていない作業は、以下で確認できます。

- [cpprefjp/siteリポジトリのタスクissue](https://github.com/cpprefjp/site/issues)
    - 担当をとりやすいようタスクissueにしているものがある
- [cpprefjp/siteリポジトリのWiki](https://github.com/cpprefjp/site/wiki)
    - CWG (Core Working Group) や LWG (Library Working Group) へのissue (Defect Report) など、タスクissueにしていない未対応タスクがすべて記載されている

C++の次のバージョンで入ることが決まった機能については、以下の方針で対応を行います。

- 次のバージョンの言語機能・ライブラリ機能の解説は、随時許可する
- ただし、Working Draftに採択された機能のみを対象とする。まだ提案中の機能は、本サイトでの解説の対象外とする
    - 例外は、機能テストマクロのようなコンパイラへの推奨機能
- 採択された機能は、Wikiの各言語バージョンのページに記載されているが、されていなかったら[C++ Standards Committee Papers](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/)のEditor's Reportで確認できる


### 優先度が低くなっている古くからある機能を記載する (難易度★★★★★★)
本サイトはなるべくすべての機能の解説を書くことを目標にしてはいますが、記載が追いついていないものがいくつかあります。

- iostream系
- C互換ライブラリ
- ロケール

これらはタスクissueにもできていませんが、手が足りず作業できていません。


## <a name="point" href="#point">貢献ポイント</a>
cpprefjpおよびboostjpでの作業は、以下のように貢献ポイントを割り振った上で、年間の貢献 (12月から翌年11月) を集計して収益をコントリビューターの方々に分配します。

分配の手順は以下のようになります：

1. コアメンバーが集計用のPull Requestを立てる
2. コントリビューターの方々からの追加・修正の指摘を募集する
3. 各コントリビューターの年間貢献ポイントと分配率を仮決定
4. 貢献ポイントの追加・修正指摘、および分配の受け入れ、または辞退の申し出を受け付ける (1週間程度)
    - 期間内に分配の受け入れ申し出がない場合は、貢献ポイントを次年繰り越す (前年まで保持)
5. 辞退者を除いて分配率および分配額を決定する
6. 入金先の情報をコアメンバー宛に伝える
    - cpprefjpの銀行口座から支払う場合は、Googleフォームを用意する予定
    - Open Collectiveから支払う場合は、後述する手順で経費申請する

お金での分配を辞退された方にも、ステッカーの配布などでお返しができればと考えています。

分配率は、各コントリビューターの年間貢献ポイントから以下の手順で決定します：

1. 前年からの繰り越しポイントがあれば加算する
2. コアメンバーとの個別合意による上限があれば、そこで打ち切る
3. 得られたポイントの0.36乗の小数点以下を切り捨てた値を「枠」とする
4. 辞退者を除いた枠の合計に対する比率を分配率とする

0.36乗の圧縮は、貢献ポイントの大きいコントリビューターに分配が集中しすぎることを避けるために行います。切り捨てのため、枠の境界に近いコントリビューターは1ポイントの判定で分配率が1枠分動きます。境界に近い方の貢献については、コアメンバーが差分を目視で確認します。

なお、マージされずにクローズされたPull Requestについては貢献ポイントの対象外とさせていただきます。

また、masterブランチにマージされずオープンなままのPull Requestについては、マージされた年に貢献ポイントをつけさせていただきます。

貢献ポイントとして含めないものには、以下があります

1. 議論への参加、問題提起、問題報告
    - Issueの発行
    - Issue / Pull Request / コミットへのコメント
    - SNS上での当Webサイトへの問題報告
2. GitHub Wikiの編集
3. 貢献ポイントの集計作業
    - [集計ツール](https://github.com/cpprefjp/stats_contribution)の開発
    - 本ページの「貢献ポイント」節の編集 (ポイントの調整・ルール作り)
    - `start_editing/contribution_stats_*.md`の編集
4. スポンサーの追加・削除・修正
5. 画像の追加・削除・修正
6. 巻き戻した変更 (revert)
    - 集計期間の終了時点でその変更が残っていないもの (revertされた、または後から書き直されたもの) が該当する
    - 規格側で機能が取り消されたことへの追従は、仕様変更への対応なのでfixlとする
7. `package-lock.json`の更新
    - ただし`npm audit`によるセキュリティ修正は、`package-lock.json`のみの変更であっても`tool/security`の対象とする

貢献ポイントの集計方法として、以下の注意事項があります

- 同年内の当人による同ページへの複数の修正は、以下をすべて満たす場合に1行にまとめる。タグは、まとめる各作業のタグごとに件数の最大値を採る (合計はしない)。まとめた結果が1ページだけの場合は、もっとも大きいタグだけを残す
    - 前の作業から30日以内であること (同一Pull Request内の微調整は60日以内)
    - そのコミットが触ったページが5ページ以下であること。ただし前の作業とページがすべて一致する場合は対象とする
    - まとめ先の作業より貢献ポイントが大きくないこと
    - 対応している提案文書・Issueが異なる場合はまとめない
    - 年間を通して何度も更新されるページは、「同じページ」の判定に使わない。`implementation-status.md`、`implementation.md`、`lang/cppXX.md`、`*/feature_test_macros.md`、`reference.md`、`index.md`が該当する
- 同年に自分が作成したページへの追記も、作成したときの作業にまとめる
    - ただし仕様変更への対応 (fixl) と動作確認 (compiler) は別の価値として数える。規模が大きいだけの追記はまとめる
- 同ページ内に対する複数の修正は、大きい貢献ポイントにまとめる場合がある
    - リンク追加・修正を含む説明修正は、fixmやfixlなどにまとめる
- ページを追加するコミットに含まれる、同じ階層または親階層のページへの軽微な修正は、addref / addlang / addpage に含める
    - 追加したページへのリンクを張るための親ページの修正などが該当する
    - 差分が関連項目・参照リンク・コード修飾だけのページは、`link`としてページ単位で数える
    - それ以外の軽微な修正は、コミット全体で`link`1件として数える
    - 1ページあたりの変更が40行を超える修正は、規模の大きい修正として別に数える
- ツール系の作業は、同一Pull Request内の複数のコミットを1行にまとめる
    - 機能追加のPull Request内での調整や、その機能自体の不具合修正は、機能追加に含める
    - 別の人があとから直した不具合は、独立した作業として`tool/fixbug`で数える
- 共同コミット (Co-author) は全員に貢献ポイントがつくものとする
    - ただしボットおよび生成AIがCo-authorの場合は対象外とする
- 変更が空白のみで、読者に見える差がないものは貢献ポイントの対象外とする
    - 末尾改行の追加・削除、余分な空白の削除などが該当する
    - 表示が変わる空白の調整 (箇条書きのインデントなど) は`fixs`とする
- ページの削除は、それ自体には貢献ポイントをつけない
    - 不要になったページや、規格に存在しない内容のページの削除が該当する
    - 削除に伴う親ページや関連項目の修正は、通常どおり数える
- ボットによるコミットは貢献ポイントの対象外とする
    - ただし動作確認してマージした作業には価値があるため、マージした人に貢献ポイントをつける
    - dependabotによる依存ライブラリの更新は、マージした人の`tool/updatelib`とする
        - `tool/updatelib`は直接使用のライブラリ単位なので、直接使用しているライブラリの更新に限る
        - `package-lock.json`のみが変更される更新は、依存ライブラリの依存ライブラリの更新なので対象外とする

貢献ポイントの集計対象となるリポジトリは以下です

- <https://github.com/cpprefjp/site>
- <https://github.com/cpprefjp/site_generator>
- <https://github.com/cpprefjp/kunai>
- <https://github.com/cpprefjp/kunai_config>
- <https://github.com/cpprefjp/crsearch>
- <https://github.com/boostjp/site>

<https://github.com/cpprefjp/markdown_to_html>は、site_generatorに統合されてarchiveされたため、2026年分から集計対象外としています。統合以降の作業はsite_generator側で集計します。


### cpprefjp

| タグ | ポイント | 説明 |
|-----|---------|------|
| cpprefjp/typo     |  1 | 誤字・脱字・スペルミスの修正 (ページ単位)。サンプルコードの非コメント部分の修正はfixsまたはfixm |
| cpprefjp/link     |  2 | 関連項目・参照リンクなどの追加・修正、nolinkの解除、グローバル修飾・コード修飾の適用 (ページ単位)。LWG Issueなどを参照に追記するだけの場合もこれにあたる (付随する説明の箇条書きを含む) |
| cpprefjp/addref   | 20 | リファレンスを1ページ追加 |
| cpprefjp/addlang  | 20 | 言語機能を1ページ追加 |
| cpprefjp/addpage  | 20 | その他ページ追加 (articleや編集者向けページなど) |
| cpprefjp/fixs     |  2 | 既存ページへの修正 : small 直しても直さなくてもサイトの価値が変わらない程度の軽微な修正 (ページ単位)。空白・記法の調整、表記ゆれの統一、文体・言い回しの統一、見出しのレベルの変更、空の見出しの削除、不要なインクルードの削除、未確認の処理系欄の削除など。スクリプトによる一括修正 (スクリプト自体はtool系で別途評価。コミットメッセージにその旨の記載があるか、スクリプトがコミットに含まれている場合に限る) |
| cpprefjp/fixm     |  5 | 既存ページへの修正 : medium 読者のユーザビリティに影響を与える修正 (ページ単位)。追加説明、サンプルコード追加、訳語追加 (訳語単位)、用語追加 (用語単位)。誤字・説明の言い換えの範囲を超える間違い修正。サンプルコードや仕様での変数名の間違い修正。サンプルコードでのコンパイル・実行に影響のある変更、不足していたインクルードの追加。本サイト側の書き間違い (誤記・書き漏れ・コピーしたままの記述) の修正。メタ情報の付与 (`meta alias`は検索キーワードの追加にあたる) |
| cpprefjp/fixl     | 10 | 既存ページへの修正 : large 以下のいずれかに該当するもの (ページ単位)。(1) 規格の仕様変更への対応。提案文書の適用、LWG IssueやCWG Issueにもとづく仕様記述の変更、規格の欠陥報告 (DR) による規定・明確化・訂正への追従、規格側で機能が取り消されたことへの追従が該当する。(2) 関連項目ではない関数一覧の表に関数を足すこと。(3) 実装例の追加。(4) 1ページあたり40行を超える説明の大幅な書き直し。ただし本サイト側の書き間違いの修正は、規模にかかわらずfixmとする |
| cpprefjp/compiler |  2 | 動作確認できたコンパイラバージョンの記載、および処理系のバージョン情報。ライブラリ機能・言語機能ともページ単位、`implementation-status.md`は更新した表の行数を件数とする。未確認の処理系欄を削除するだけの場合は、動作確認をしていないのでfixsとする |

機能追加での機能表への列の追加は、linkではなくfixlにあたる。

仕様変更への対応としてfixlを付けるには、変わった規格を指す根拠 (提案文書の番号、LWG / CWG Issueの番号、C++のバージョン) が、コミットメッセージに現れている必要がある。根拠が書かれていない場合はfixmとして扱うので、仕様変更への対応はコミットメッセージに提案文書の番号またはIssueの番号を書くこと。

tool系のsmall / medium / largeは、以下のように分ける。

- small : 既存の仕組みの範囲内で、1箇所を直す程度のもの
- medium : 複数箇所にわたる変更、または仕組みの振る舞いが変わるもの
- large : 仕組みそのものを置き換えるもの、または新しい仕組みを導入するもの

Markdown以外のファイルは、以下のように数える。

| ファイル | タグ |
|---------|------|
| `GLOBAL_QUALIFY_LIST.txt` / `PRIMARY_OVERLOAD_SPECIALIZATION.txt` | cpprefjp/link (ページ単位ではなく1コミット1件) |
| `GLOBAL_DEFINED_WORDS.json` | cpprefjp/fixm (追加・変更した用語を件数とする) |
| `image/`配下の画像 | 対象外 |
| `.gitignore`、`CODEOWNERS`、エディタ設定などの開発環境・運用設定ファイル | 対象外 |
| CIスクリプト、`site_generator`や`kunai`などのコード | tool系で評価する |


### boostjp

| タグ | ポイント | 説明 |
|-----|---------|------|
| boostjp/typo     |  1 | 誤字・脱字の修正 (ページ単位) |
| boostjp/link     |  2 | 関連項目・参照リンクなどの追加・修正、nolinkの解除 (ページ単位) |
| boostjp/releases |  5 | Boostリリースノート1件追加 small : maintenance workなどの軽微で小さなリリースノート (タイトル含めず2行以下) |
| boostjp/releasem | 10 | Boostリリースノート 1件追加 medium : タイトル含めず10行以下の中程度の大きさ。新ライブラリ。既知の問題 (1リリースのライブラリ単位で1件とする) |
| boostjp/releasel | 20 | Boostリリースノート 1件追加 large : mediumを超える大きさ。1リリース分のテスト済みコンパイラの全記載 |
| boostjp/fixs     |  2 | 既存ページへの修正 : small 軽微な修正、コード修飾追加 (ページ単位) |
| boostjp/fixm     |  5 | 既存ページへの修正 : medium 追加説明、訳語追加 (ページ単位) |
| boostjp/addrefs  | 10 | Boost逆引きリファレンス : small (1例追加) |
| boostjp/addrefm  | 20 | Boost逆引きリファレンス : medium (標準C++のバージョンアップ対応1例単位、Boostのバージョンアップ対応1例単位) |

リリースノートのページを新規に追加した場合、ページ追加自体には貢献ポイントをつけず、記載したリリースノートの件数で数える。

### ツール類

CIスクリプト、site_generator、kunaiなど。

| タグ | ポイント | 説明 |
|-----|---------|------|
| tool/fixbug     | 30 | バグ修正 |
| tool/improves   | 10 | コード改善 : small。typo検出テーブルへの追加。submodule更新 |
| tool/improvem   | 30 | コード改善 : medium。git submodule / npm moduleのリリース作業 (package.jsonの更新) |
| tool/improvel   | 50 | コード改善 : large |
| tool/updatelib  | 20 | 外部依存ライブラリのアップデート (直接使用のライブラリ単位) |
| tool/security   | 50 | セキュリティアップデート (npm audit) |
| tool/updatelangs | 10 | 使用言語のアップデート : small (とくにコード変更なく更新できた) |
| tool/updatelangm | 30 | 使用言語のアップデート : medium (多少のコード修正で更新できた) |
| tool/updatelangl | 50 | 使用言語のアップデート : large (大きいまたはむずかしいコード修正をして更新できた) |
| tool/adds       | 30 | 新たな仕組みの導入 small : (C++バージョン追加、カテゴリ追加など) |
| tool/addm       | 50 | 新たな仕組みの導入 medium |
| tool/addl       | 100 | 新たな仕組みの導入 large : キーワード自動リンク、相対リンク対応、CIによる検証の追加、依存ライブラリ更新の自動化など、長期的に価値が続くもの。継続的に回る仕組みが増えたかで判断し、新しいファイルを作ったか既存のファイルに追加したかは問わない |

### その他

| タグ | ポイント | 説明 |
|-----|---------|------|
| ignore | 0 | 貢献ポイントの対象外 (ほかのコミットと合算するときなど) |


### 貢献ポイントの集計ページ

- [2023年](start_editing/contribution_stats_2023.md)
- [2024年](start_editing/contribution_stats_2024.md)
- [2025年](start_editing/contribution_stats_2025.md)
- [2026年](start_editing/contribution_stats_2026.md)
