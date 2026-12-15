# designer-admin 出典台帳: 詳細画面

`sources.md` から主題別に分けた出典台帳の一部（S034〜S047 の 14 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 詳細画面

### S034 Cloudscape（AWS） components/key-value-pairs

> Don't collapse or truncate data using ellipses (...) or other characters; always show the full string for both label and value.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/key-value-pairs/
- URL（原稿）: https://cloudscape.design/components/key-value-pairs/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: キーと値の並びでは省略記号で切らない。表のセルでは切り詰めが既定なのと対照的に、詳細画面では全文を見せる。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 詳細,キーと値,切り詰め

### S035 Cloudscape（AWS） patterns/resource-management/details/details-page

> Place the most relevant information about the resource in this container.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/resource-management/details/details-page/
- URL（原稿）: https://cloudscape.design/patterns/resource-management/details/details-page/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 詳細ページの先頭の『概要コンテナ』に最も関連する情報を置く（キーと値で組む）。タイトルは資源名か ID でパンくずの最後と一致させる。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 詳細,取捨

### S036 Cloudscape（AWS） patterns/resource-management/details/details-page-as-hub

> Use containers to provide a functional preview of the first five items from the related resources page.
>
> Users can choose this link to navigate to a new page to view the full set of related resources.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/resource-management/details/details-page-as-hub/
- URL（原稿）: https://cloudscape.design/patterns/resource-management/details/details-page-as-hub/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 関連資源は先頭 5 件を機能するプレビューとして出し、全件は別ページへ。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 詳細,数値,関連

### S037 GitLab Pajamas attribute-list.md

> If you have too many attributes and risk overwhelming users, consider grouping related attributes or using a table instead.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/components/attribute-list
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/components/attribute-list.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 属性リスト（キーと値）は 1 つの実体の読み取り専用メタデータ向け。複数の実体を比べるなら表。ラベルは実体間で一貫させ、値だけ変える。
- ライセンス: design.gitlab.com: MIT
- タグ: 詳細,キーと値

### S038 GOV.UK Design System index.md

> Think carefully before you remove row borders. Borders help many users find and read information that’s laid out in rows, especially users who zoom in on pages or use assistive technologies to magnify their screen.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design-system.service.gov.uk/components/summary-list/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/summary-list/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: キーと値の行の罫線は、行と操作（変更リンク）を結び付ける。拡大して使う利用者に効くので安易に消さない。欠けている値は『変更』でなく入力へのリンクを値の欄に出す。
- ライセンス: govuk-design-system: MIT（Crown copyright）
- タグ: 詳細,キーと値,罫線

### S039 ITmedia NEWS「使いにくい表・テーブル UI の改善点」（詳細への導線）

> テーブルの詳細画面への導線は、ユーザーが迷わないよう、目立つ1カ所のみにしましょう。
> ラジオボタンの操作を挟むと、操作に2回のクリックが必要になり、ユーザーの手間が増えます。

- 媒体・日付: ITmedia NEWS（記者: 川村将人、ベイジの解説）、公開 2022-05-12・更新 2022-06-16
- URL: https://www.itmedia.co.jp/news/article/2205/12/1220512045/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 詳細画面への入口は 1 か所に絞り（主要な列をリンクにするか、詳細ボタンだけの列）、行を選んでから詳細ボタンを押す 2 段階にしない。
- 使いどころ: 一覧から詳細への入口

### S040 GENIEE SFA/CRM のプロダクトデザイナー「業務システムのフロントリニューアルで重視していること」（詳細画面の作り直し）

> 基本情報や関連など分類でタブ分け。特定箇所へすぐに移動できるアンカーリンクも用意し、見たいものに集中でき、欲しい情報へ辿り着く時間が短縮されるよう改修。
> 今見ているレコードを子とし、そのレコードの親と孫にあたるレコードを同画面で表示・編集できるように改修。

- 媒体・日付: Zenn（GENIEE TechBlog）、2025-04-18
- URL: https://zenn.dev/geniee/articles/b1573d1aff7a42
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Zenn の記事。短い引用にとどめる。
- 要旨: 全項目を縦に積んでいた詳細画面を、分類ごとのタブとアンカーリンクに改め、親・子のレコードを同じ画面で参照・編集できるようにした。詳細画面は「どれだけ速く・多く欲しい情報を得られるか」で評価し、一覧性を重んじる、という立場。
- 使いどころ: 詳細画面の節の分け方。関連レコードの見せ方

### S041 Page Laubheimer（Nielsen Norman Group）

> Table design should support four common user tasks: find records that fit specific criteria, compare data, view/edit/add a single row’s data, and take actions on records.

- 媒体・日付: NN/g「Data Tables: Four Major User Tasks」, 2022-04-03
- URL: https://www.nngroup.com/articles/data-tables/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の設計を 4 つの作業（探す・比べる・1 行を見る/編集する・操作する）で分ける枠。業務用の大きな表が対象で、商品比較表は対象外と記事が断っている。

### S042 Page Laubheimer（Nielsen Norman Group）

> first column should be a human-readable record identifier instead of a “mystery meat” automatically generated ID

- 媒体・日付: NN/g「Data Tables: Four Major User Tasks」, 2022-04-03
- URL: https://www.nngroup.com/articles/data-tables/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 先頭列は自動採番の ID ではなく、人が読んで見つけられる名前にする、の根拠。DB の列をそのまま並べる設計への反証。

### S043 Page Laubheimer（Nielsen Norman Group）

> The default order of the columns should reflect the importance of the data to the user and related columns should be adjacent.

- 媒体・日付: NN/g「Data Tables: Four Major User Tasks」, 2022-04-03
- URL: https://www.nngroup.com/articles/data-tables/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 列の既定の並びは DB の定義順ではなく利用者にとっての重要度。関連する列は隣に置く。

### S044 Page Laubheimer（Nielsen Norman Group）

> A card-based presentation of multivariate data requires users to spatially reorient each time they move their eyes from one card to another, making comparison tasks cognitively effortful and slow.

- 媒体・日付: NN/g「Data Tables: Four Major User Tasks」, 2022-04-03
- URL: https://www.nngroup.com/articles/data-tables/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 比較が主作業なら、カードを並べるより表。カード並べすぎへの批判の根拠として使える。

### S045 Page Laubheimer（Nielsen Norman Group）

> Freeze header rows and header columns (if the table is larger than the screen).
>
> Borders, zebra striping, and hover-triggered highlighting of a record can all help.

- 媒体・日付: NN/g「Data Tables: Four Major User Tasks」, 2022-04-03
- URL: https://www.nngroup.com/articles/data-tables/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見出し行・見出し列の固定。罫線・ゼブラ・行のホバー強調も「位置を見失わない」ための手段として同じ節で挙げられている（ゼブラの是非は S146 と食い違う）。

### S046 Page Laubheimer（Nielsen Norman Group）

> The big downside with a modal implementation (and why we generally don’t recommend modals for deep editing work) is that it will cover adjacent records in the table and the user won’t be able to reference or copy data from a similar record.

- 媒体・日付: NN/g「Data Tables: Four Major User Tasks」, 2022-04-03
- URL: https://www.nngroup.com/articles/data-tables/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 編集をモーダルにしない理由（隣の行を参照・コピーできない）。

### S047 Page Laubheimer（Nielsen Norman Group）

> A nonmodal side panel allows for the full display (and editing) of a single record while still allowing the user to view the rest of the table’s data.

- 媒体・日付: NN/g「Data Tables: Four Major User Tasks」, 2022-04-03
- URL: https://www.nngroup.com/articles/data-tables/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 一覧から詳細へ入る形として、非モーダルの横パネルを勧める。詳細画面の「入り方」の根拠。
