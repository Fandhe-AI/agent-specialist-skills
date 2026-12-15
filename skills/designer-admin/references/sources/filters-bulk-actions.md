# designer-admin 出典台帳: 絞り込み・一括操作

`sources.md` から主題別に分けた出典台帳の一部（S108〜S134 の 27 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 絞り込み・一括操作

### S108 Cloudscape（AWS） components/table

> Only use filtering, pagination, and sorting if there are more than five items in the table.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 絞り込み・ページ送り・並べ替えは 5 件を超える表だけ。一度有効にしたら、絞り込みで 0 件になっても消さない（同ページの続く文）。数値は Cloudscape の目安で根拠の記載なし。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,数値,絞込

### S109 Cloudscape（AWS） components/table

> Don't show the number of selected items if nothing has been selected.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 選択 0 件のとき『0/150』を出さない。小さいが、状態表示の取捨選択（出さない情報）の好例。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,一括,取捨

### S110 Cloudscape（AWS） components/table

> To prevent users from performing actions on items they may not know are selected, reset item selection across pagination, sorting, filtering, page size changes, and collapsing an expandable row.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ページ送り・並べ替え・絞り込み・表示件数の変更で選択を解除する（見えていない行への一括操作を防ぐ）。PatternFly の bulk selection は選択を保持する設計で食い違う。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,一括

### S111 Carbon（IBM） usage.mdx

> Include up to five actions within the table toolbar. More actions can be made available through an overflow menu, combo button, or similar components.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/components/data-table/guidelines
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/data-table/usage.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表のツールバーの操作は 5 つまで。超えたらオーバーフローメニュー。
- ライセンス: carbon-website: Apache-2.0
- タグ: 表,操作,数値

### S112 Carbon（IBM） index.mdx

> If the filter(s) can be hidden in either a drawer, dropdown, or menu, then there should be an indicator visible on the closed filter state that informs the user that filters have been applied.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/filtering
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/filtering/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 絞り込みを閉じた状態でも『適用中』が分かる印（最低でも適用数とクリア）を出す。
- ライセンス: carbon-website: Apache-2.0
- タグ: 絞込

### S113 PatternFly（Red Hat） bulk-selection.md

> In these instances, the selection state persists

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/patterns/bulk-selection/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/patterns/bulk-selection/bulk-selection.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 全文は『…選択状態は、操作が終わった後も、利用者が意図的に変えるまで保持される』。Cloudscape の『ページ送り・並べ替えで選択を解除』と食い違う。
- ライセンス: patternfly-org: MIT
- タグ: 一括,食い違い

### S114 PatternFly（Red Hat） filters.md

> Filters between attribute categories should be combined with a boolean “AND” operator.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/patterns/filters/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/patterns/filters/filters.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 属性が異なる絞り込みは AND、同じ属性内は OR で結ぶ。適用中の条件はラベルで見せ、個別に外せる。
- ライセンス: patternfly-org: MIT
- タグ: 絞込

### S115 GitLab Pajamas table.md

> These actions should be visible at all times rather than showing on-hover.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/components/table
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/components/table.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 行の操作は常に表示し、hover で出さない。見出し『Actions』を付ける。Carbon は既定で常時表示・hover 表示も選べる、と両方を認める。
- ライセンス: design.gitlab.com: MIT
- タグ: 表,操作

### S116 デジタル庁デザインシステムβ版「テーブル／データテーブル（使い方）」（並べ替え・全選択）

> ソート可能な列のヘッダーセルを下線つきテキストで表示します。
> ソートが可能であることを示すためにソートアイコンを表示します。
> この状態でテーブルヘッダーのチェックボックスを選択した場合、すべての行が選択されます。

- 媒体・日付: デジタル庁デザインシステムβ版 v2.18.2、ページ更新 2026-10-14
- URL: https://design.digital.go.jp/dads/components/table/usage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: デジタル庁デザインシステムの出典記載の規定（利用上の注意事項）に従い、出典を示して短く引用する。編集・加工はしない。
- 要旨: 並べ替えできる列は見出しに下線、昇順・降順・未適用の 3 通りのアイコンで状態を示す。選択済みと未選択が混在するとき、見出しのチェックボックスはマイナス表示になり、押すと全行が選択される。SmartHR（S269）は同じ操作で全解除になる。
- 使いどころ: ソート表示の約束事。全選択の挙動の流派差（S269）

### S117 freee Vibes（フリー株式会社のデザインシステム）「コレクション画面」の構成

> コレクション画面は以下の3種類のエリアに分解されます
> フィルターされたオブジェクトの表示エリア
> フィルターされたオブジェクトに対する操作エリア
> オブジェクト全体に対する操作エリア

- 媒体・日付: freee/vibes examples/Collection.mdx、commit 94af08a397（コミット日 2024-01-19）
- URL: https://github.com/freee/vibes/blob/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- URL（原稿）: https://raw.githubusercontent.com/freee/vibes/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Apache License 2.0（リポジトリ直下の LICENSE.txt。2026-11-16 に確認）。引用可。
- 要旨: 一覧画面を「絞り込んだ結果の表示」「絞り込んだ結果への操作（一括操作・件数変更・エクスポート）」「全体への操作（新規作成・インポート・フィルター操作）」の 3 エリアに分ける。SmartHR の表の周りの 2 分類（S256）に近いが、操作の対象範囲（絞り込み結果か全体か）で切る点が異なる。
- 使いどころ: 一覧画面のエリア分け。対象範囲で操作を分ける考え方

### S118 freee Vibes「コレクション画面」（表の作り）

> 可能なかぎりすべてのカラムをソート可能にしてください
> データの表示条件（フィルタ、ソート、ページングなど）が変更された場合、チェックボックスを未選択状態に戻してください
> いわゆる「無限スクロール」にはしないでください

- 媒体・日付: freee/vibes examples/Collection.mdx、commit 94af08a397
- URL: https://github.com/freee/vibes/blob/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- URL（原稿）: https://raw.githubusercontent.com/freee/vibes/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Apache License 2.0（リポジトリ直下の LICENSE.txt。2026-11-16 に確認）。引用可。
- 要旨: 全列をできるだけ並べ替え可能にし、条件を変えたら選択を戻し、無限スクロールではなくページャーを使う。SmartHR（S256・S267）は件数を 20〜50 件のページ送りとしており、無限スクロールを避ける点は共通。
- 使いどころ: 表の標準仕様（ソート・選択の初期化・ページング）

### S119 freee Vibes「コレクション画面」（行クリックと行内ボタン）

> 各行をクリックすることで、それぞれのオブジェクト個別の画面（シングル画面）に遷移させるか、シングルを表現するダイアログを開くことができます
> ただし、それらのアクションはシングル画面やダイアログでも実行可能にしてください。

- 媒体・日付: freee/vibes examples/Collection.mdx、commit 94af08a397
- URL: https://github.com/freee/vibes/blob/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- URL（原稿）: https://raw.githubusercontent.com/freee/vibes/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Apache License 2.0（リポジトリ直下の LICENSE.txt。2026-11-16 に確認）。引用可。
- 要旨: 行クリックで個別画面かダイアログへ入れる。行内のショートカットボタンは許すが、同じ操作を個別画面でも必ずできるようにする。行全体のリンクを不可とするデジタル庁（S020）や、名前リンクだけを入口にする SmartHR（S259）とは入口の考え方が異なる。
- 使いどころ: 詳細への入り方の流派差

### S120 freee Vibes「インポートウィザード」

> アップロードされたファイルの内容から、インポート後の状態を表示しています。エラーがある場合には MessageIcon で表現してください。
> インポート作業を実行中のステップです。前のステップには戻れなくなっています。

- 媒体・日付: freee/vibes examples/ImportWizard.mdx、commit 94af08a397
- URL: https://github.com/freee/vibes/blob/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/ImportWizard.mdx
- URL（原稿）: https://raw.githubusercontent.com/freee/vibes/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/ImportWizard.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Apache License 2.0（リポジトリ直下の LICENSE.txt。2026-11-16 に確認）。引用可。
- 要旨: ファイルの取り込みを、準備・内容確認・実行中・完了の 4 ステップにし、実行前に取り込み後の状態とエラーを見せ、実行中は戻れなくする。CSV 取り込みが日常業務である国内の管理画面で、確認画面の置き所の手本になる。
- 使いどころ: CSV 取り込みの確認ステップ（S271 と併せる）

### S121 ITmedia NEWS「使いにくい表・テーブル UI の改善点」（一括操作の近接・非活性）

> チェックボックスで選択中の件数を併せて表示するとより関連性が分かりやすくなります。
> ボタンを非表示にしてしまうと、機能があること自体に気付けなくなる可能性があるため、非活性がおすすめです。

- 媒体・日付: ITmedia NEWS（記者: 川村将人、ベイジの解説）、公開 2022-05-12・更新 2022-06-16
- URL: https://www.itmedia.co.jp/news/article/2205/12/1220512045/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 一括操作のボタンは選択チェックボックスの近くに置き、選択件数を併せて出し、未選択のときは非表示にせず押せない状態（非活性）にする。SmartHR（S268）は未選択時の文言を用意し、一括操作エリアの常時表示を条件付きで勧める。
- 使いどころ: 一括操作の見せ方。S268 と対比

### S122 ITmedia NEWS「6 つの NG ボタン」（ボタンの強弱と数）

> Primaryは1画面の中に1～2個に留め、その他はサブ機能としてSecondary以降を使います。
> 画面がボタンでいっぱいになってしまった時はこのような視点で整理し、ぐっと使いやすい機能の実現を目指しましょう。

- 媒体・日付: ITmedia NEWS（記者: 天野謙作、ベイジの解説）、公開 2022-04-21
- URL: https://www.itmedia.co.jp/news/article/2204/19/1220419086/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: ボタンは主・副・三次の 3 段で重要度を付け、主は 1 画面に 1 から 2 個。B2B SaaS は機能が増えてボタンであふれやすいという前提から、整理の視点を示す。
- 使いどころ: ボタンの強弱。機能追加でボタンが増える失敗

### S123 ITmedia NEWS「6 つの NG ボタン」（今使えないボタン）

> ステータスが変わると使えるようになることを伝えたいなら、非活性ボタン（表示はするが押せないボタン）を採用しましょう。
> 「削除」など注意が必要なボタンは赤字にします。赤字を認識しにくいユーザーでも分かるようにアイコンもつけるとより効果的です。

- 媒体・日付: ITmedia NEWS（記者: 天野謙作、ベイジの解説）、公開 2022-04-21
- URL: https://www.itmedia.co.jp/news/article/2204/19/1220419086/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 現在の状態で使えない操作は、原則は非表示。業務上これから使えるようになることを見せたいときは非活性にする。危険なボタンは赤と、色だけに頼らないアイコンで示す。S121 の「一括操作は非活性」と、状態によっては非表示という使い分けがある。
- 使いどころ: 状態に応じた操作の出し分け

### S124 ITmedia NEWS「6 つの NG ボタン」（ラベル）

> 「処理」「実行」など操作の対象が不明瞭でシステム目線のラベルも、ユーザーには何が起こるのか伝わりにくいので避けた方がよいでしょう。

- 媒体・日付: ITmedia NEWS（記者: 天野謙作、ベイジの解説）、公開 2022-04-21
- URL: https://www.itmedia.co.jp/news/article/2204/19/1220419086/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 「処理」「実行」のようなシステム目線のラベルや、名詞 1 語のラベルは何が起こるか分からない。「メール送信」を「メール作成」へ直す例のように、押した結果とラベルのずれを無くす。
- 使いどころ: ボタンの文言。SmartHR（S278）の短い動詞と併せて使う

### S125 ITmedia NEWS「6 つの NG ボタン」（配置と危険な操作）

> 内容の変更を伴わない「印刷」「操作履歴」のような機能は画面上部に、内容の変更に関わる「編集」「削除」などは画面下部に。

- 媒体・日付: ITmedia NEWS（記者: 天野謙作、ベイジの解説）、公開 2022-04-21
- URL: https://www.itmedia.co.jp/news/article/2204/19/1220419086/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 参照系の操作は画面上部、変更・削除は画面下部へ置く、という配置案。破壊的な操作を詳細ビューの見出し側のドロップダウンに入れる SmartHR（S259）とは配置の考え方が違い、どちらも「危険な操作を目立つ主操作から離す」点で共通する。
- 使いどころ: 危険な操作の置き場所の流派差

### S126 SOMPO Digital Lab デザインチーム（UI デザイナー）「データを操作するアプリケーションのデザイン・開発しやすさと使いやすさを実現する 71 のポイント」（表示）

> 文字量は全部表示されるか、省略されるか？省略される場合は全量はどこで確認できるか？
> ０or何も入ってないときはどう表示されるか？
> 表示したい項目を選択できる必要はあるか？

- 媒体・日付: note、2023-03-22
- URL: https://note.com/sompo_sprint/n/n0be82318f59a
- 取得日: 2026-11-16
- 検証区分: A
- 備考: note の記事。1 から 3 文の引用にとどめる。
- 要旨: データを操作する画面で抜けやすい検討事項を、チェック項目として列挙した記事（見た目の配色やボタンの大きさは対象外と明記）。表示では、文字量の処理、空の値、列の選択の要否が項目に挙がる。答えを示すのではなく「聞くべき問い」の一覧として使える。
- 使いどころ: 設計レビューの問いの一覧（一覧・詳細）

### S127 SOMPO Digital Lab デザインチーム「71 のポイント」（一覧の操作と保持）

> 列の一部を固定表示させる必要はあるか？
> 一括操作ボタンは選択後活性化する挙動になっているか？
> 一度設定した表示内容の順番や条件はどこまで保持されるか？
> エンプティステートは考えられているか？

- 媒体・日付: note、2023-03-22
- URL: https://note.com/sompo_sprint/n/n0be82318f59a
- 取得日: 2026-11-16
- 検証区分: A
- 備考: note の記事。短い引用にとどめる。
- 要旨: 一覧の操作面では、列固定、一括操作の活性化、設定した表示順・条件の保持範囲、空の状態を問いとして挙げる。「保持」は他の指針があまり扱わない論点。
- 使いどころ: 保存したビュー・条件の保持の論点

### S128 GENIEE SFA/CRM のプロダクトデザイナー「業務システムのフロントリニューアルで重視していること」（一覧から離れずに進める）

> 管理者や営業担当者など、役職ごとにその画面でどこまでの業務をしたいのかは変わってきます。
> 業務フローは、どんな組織も必ずこのフローで業務を進めるというものはなく、組織ごとに正解が違います。

- 媒体・日付: Zenn（GENIEE TechBlog）、2025-04-18
- URL: https://zenn.dev/geniee/articles/b1573d1aff7a42
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Zenn の記事。短い引用にとどめる。
- 要旨: 役職ごとに一覧でやりたい作業の範囲が違うため、一覧から遷移せず業務を進められることを重視した。業務の流れは組織ごとに違うので、並び替え・名前の変更など利用者側のカスタマイズ性も業務システムの要点とする。ユーザーインタビューで「見たいリストを複数ブックマークしておく運用」を見つけてタブ化した話も含む。
- 使いどころ: 役割別の一覧の出し方。保存したビューの根拠

### S129 Rachel Krause（Nielsen Norman Group）

> provide a Select All option, use a contextual action bar, and give users clear feedback with the option to undo actions

- 媒体・日付: NN/g「Bulk Actions: 3 Design Guidelines」（動画）, 2025-03-17（ページ表示）
- URL: https://www.nngroup.com/videos/bulk-actions-design-guidelines/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 一括操作の 3 指針（全選択・選択時に現れる操作バー・結果の明示と取り消し）。

### S130 Pencil & Paper（デザイン会社）

> It’s also important to make sure you provide an option to reset the view to its original (a.k.a default or full) state.

- 媒体・日付: Pencil & Paper「Data Table UX Patterns & Best Practices」（日付はページに明記なし）
- URL: https://www.pencilandpaper.io/articles/ux-pattern-analysis-enterprise-data-tables
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 保存したビューを持つなら初期状態へ戻す手段も置く。

### S131 Kate Moran（Nielsen Norman Group）

> Relevance to users is the ultimate prioritization criterion.

- 媒体・日付: NN/g「Defining Helpful Filter Categories and Values for Better UX」, 2018-07-15
- URL: https://www.nngroup.com/articles/filter-categories-values/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 絞り込みの項目と値の並びは、利用者にとっての関連で決める。

### S132 Kate Moran（Nielsen Norman Group）

> Unintelligible jargon has no place in filters.

- 媒体・日付: 同上（S131）
- URL: https://www.nngroup.com/articles/filter-categories-values/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 内部コードの値を絞り込みの表示にそのまま出さない。業務画面では内部用語の露出に当たる。

### S133 Therese Fessenden（Nielsen Norman Group）

> Whenever there is a chance that users’ work be lost or that an action may have destructive, irreversible consequences, interrupt the users to avoid a disaster.

- 媒体・日付: NN/g「Modal & Nonmodal Dialogs: When (& When Not) to Use Them」, 2017-04-23
- URL: https://www.nngroup.com/articles/modal-nonmodal-dialog/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 取り返しのつかない操作だけは中断して確認する。S046 の「深い編集にモーダルは勧めない」と対になる。

### S134 Jakob Nielsen（Nielsen Norman Group）

> Do not use confirmation dialogs for routine actions

- 媒体・日付: NN/g「Confirmation Dialogs Can Prevent User Errors — If Not Overused」
- URL: https://www.nngroup.com/articles/confirmation-dialog/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 日常の操作に確認を付けない。取り消し（undo）を用意する方がよい、と同記事が続ける。日付はページから取っていない。
