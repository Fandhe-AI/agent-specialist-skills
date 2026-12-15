# designer-admin 出典台帳: 表と一覧（1）

`sources.md` から主題別に分けた出典台帳の一部（S001〜S018 の 18 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 引用の台帳

## 表と一覧

### S001 Cloudscape（AWS） components/table

> Use the first table column for unique identifiers of the items that are represented in the table (for example: name, id, and ARN).

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の第 1 列は一意の識別子（名前・ID）にし、詳細ページへの入口にも使う。続く規則で第 2 列は状態（関連するとき）とされる。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,列

### S002 Cloudscape（AWS） components/table

> Right-align quantitative numeric data within table cells to make them easier to compare and contrast (for example: amounts, measures, and percentages). Format this data so that all are aligned and show the same number of decimal places.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 量を表す数値は右揃えで小数桁をそろえる。日付・郵便番号・電話番号などの『分類的な数字』は左揃え（同ページの別規則）。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,数値,桁揃え

### S003 Cloudscape（AWS） components/table

> Left-align categorical numeric data within table cells (for example: dates, zip and postal codes, and phone numbers).

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数字でも合計や比較をしないもの（日付・郵便番号・電話番号）は左揃え。USWDS の monospace の例外規定と同じ考え方。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,数値,桁揃え

### S004 Cloudscape（AWS） components/table

> Don't use sticky header for continuous scrolling. We strongly recommend using pagination to give users easy and consistent access to all items without scroll.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 連続スクロールよりページ送りを強く推奨。ページ送り対無限スクロールの『ページ送り側』の根拠。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,ページ送り

### S005 Cloudscape（AWS） components/table

> Don't provide sticky column(s) where these occupy more than 70% of the available table content area, as this can hinder the readability of the scrollable content area.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 固定列が表の表示領域の 70% を超えないようにする（数値あり）。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,数値,列

### S006 Cloudscape（AWS） components/collection-preferences

> Users can choose to have long text in table cells displayed on one line and truncated, or fully displayed in multiple lines. The default is to truncate.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/collection-preferences/
- URL（原稿）: https://cloudscape.design/components/collection-preferences/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 改行しない既定（切り詰め）。利用者が『折り返し』に切り替えられる（collection-preferences の Wrap lines）。Polaris（折り返す）・Primer（折り返しが望ましい）と既定が食い違う。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,切り詰め

### S007 Cloudscape（AWS） patterns/resource-management/view/table-view

> Organize columns and rows based on the information needs of your users. To help them read the table, order the columns by importance from left to right.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/resource-management/view/table-view/
- URL（原稿）: https://cloudscape.design/patterns/resource-management/view/table-view/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 列は利用者の情報ニーズで選び、重要な順に左から並べる。取捨選択の基準を『利用者の情報ニーズ』と述べている点が要。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,列,取捨

### S008 Cloudscape（AWS） patterns/resource-management/view/table-view

> Use progressive loading when your user needs to see all the data in one view, to compare large data sets, and where context switching between pages creates a cognitive load and prevents easy comparison.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/resource-management/view/table-view/
- URL（原稿）: https://cloudscape.design/patterns/resource-management/view/table-view/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ページ送りと『もっと読む』の使い分け。比較のため全件を一画面で見たいときだけ後者。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,ページ送り

### S009 Carbon（IBM） index.mdx

> There must be at least four characters of non-truncated content in a truncated string.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/overflow-content
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/overflow-content/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 切り詰めても少なくとも 4 文字は残す。切り詰めた文字列には必ずツールチップで全文。見出し・ラベル・エラー文には切り詰めを使わない（同ページ）。
- ライセンス: carbon-website: Apache-2.0
- タグ: 表,切り詰め,数値

### S010 PatternFly（Red Hat） table.md

> The default sort order for a table should support the primary use case for the application.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/components/table/design-guidelines/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/components/table/table.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 既定の並び順は主な作業に合わせる。例: 同期状況の確認が主なら『最終同期』順、深刻度の列があるなら『深刻度の高い順』。
- ライセンス: patternfly-org: MIT
- タグ: 表,並べ替え

### S011 PatternFly（Red Hat） card-view.md

> Never use a card view to make a large amount of text-based content easier to scan. Use a table or list view instead.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/patterns/card-view/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/patterns/card-view/card-view.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: カード表示は『図や視覚表現で識別するもの』向け。文字情報の走査には表か一覧。
- ライセンス: patternfly-org: MIT
- タグ: カード,表

### S012 Primer（GitHub） data-table.mdx

> Right-align numeric values and use the tabular-num font variant when possible.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/data-table/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値は右揃え＋等幅数字（tabular-nums）。PatternFly も .pf-v6-m-tabular-nums を提供。USWDS は monospace 書体を勧める。
- ライセンス: primer/design: MIT
- タグ: 表,数値,桁揃え

### S013 Primer（GitHub） data-table.mdx

> Content truncation is available as a last resort when column widths are set.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/data-table/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 折り返しが望ましく、切り詰めは最後の手段（全文はツールチップ）。
- ライセンス: primer/design: MIT
- タグ: 表,切り詰め

### S014 Primer（GitHub） data-table.mdx

> These factors make it difficult to recommend an “ideal” page size for all use cases, but 20 rows is a good place to start.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/data-table/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 ページの行数の理想は決められないが、20 行から始める。行数に影響する要因: 絞り込めるか・列数・セルの視覚的複雑さ・見直しに要る文脈の量。
- ライセンス: primer/design: MIT
- タグ: 表,ページ送り,数値

### S015 GitLab Pajamas table.md

> Tables displaying data sets with more than 20 items should use pagination.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/components/table
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/components/table.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 20 件超でページ送り。コンパクト表は 40 件超（次の項）。
- ライセンス: design.gitlab.com: MIT
- タグ: 表,ページ送り,数値

### S016 GitLab Pajamas table.md

> Do not apply vertical lines between columns. In general, tables without vertical lines look better and are easier to scan and read.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/components/table
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/components/table.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 縦罫線は引かず、行の下に横罫線（最終行にも）。表を囲む枠も付けない。Polaris は表を入れ子にするとき罫線を使う、と別の場面を述べる。
- ライセンス: design.gitlab.com: MIT
- タグ: 表,罫線

### S017 GitLab Pajamas table.md

> If the data in each row needs to be compared to data in other rows then maintain the tabular layout.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/components/table
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/components/table.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 狭い画面の扱い: 行同士を比べるなら表のまま横スクロール、各行が独立して読めるなら行ごとの組に積む、行内の操作を見落とさせたくないなら積む。
- ライセンス: design.gitlab.com: MIT
- タグ: 表,狭い画面

### S018 USWDS usability.md

> Take care not to vary units or formatting within the same column. Instead, normalize values so they can be easily compared.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://designsystem.digital.gov/components/table/
- URL（原稿）: https://raw.githubusercontent.com/uswds/uswds-site/af13d80f071c3d897bee422f51954d9d7d156474/_components/table/guidance/usability.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同じ列で単位や書式を混ぜない（日数の列に週が混ざるなど）。
- ライセンス: uswds-site: CC0 / 米国政府著作物
- タグ: 表,数値,単位
