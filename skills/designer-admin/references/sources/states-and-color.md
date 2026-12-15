# designer-admin 出典台帳: 状態・色

`sources.md` から主題別に分けた出典台帳の一部（S048〜S065 の 18 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 状態・色

### S048 Cloudscape（AWS） components/status-indicator

> Never rely on color alone to communicate information.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/status-indicator/
- URL（原稿）: https://cloudscape.design/components/status-indicator/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 色だけに頼らない。状態表示は必ず文言（と記号）を伴う（直前の Do: Always include text）。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 状態,アクセシビリティ

### S049 Carbon（IBM） index.mdx

> While we won’t set a strict limit, having more than five or six indicators can overwhelm users and make it harder for them to focus.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/status-indicators
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/status-indicator-pattern/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 状態印は 5〜6 個が目安（厳密な上限ではないと明記）。
- ライセンス: carbon-website: Apache-2.0
- タグ: 状態,取捨,数値

### S050 Carbon（IBM） index.mdx

> When multiple statuses are consolidated, use the highest-attention color to represent the group.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/status-indicators
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/status-indicator-pattern/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 複数の状態を 1 つにまとめるときは、最も注意を要する色（緑・黄・赤なら赤）で代表させる。
- ライセンス: carbon-website: Apache-2.0
- タグ: 状態,集計

### S051 Carbon（IBM） index.mdx

> And for WCAG compliance, at least three of these elements must be present.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/status-indicators
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/status-indicator-pattern/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 状態印は記号・形・色・文言の 4 要素のうち 3 つ以上を備える（WCAG 適合のため、と Carbon が述べる）。
- ライセンス: carbon-website: Apache-2.0
- タグ: 状態,アクセシビリティ,数値

### S052 PatternFly（Red Hat） status-and-severity.md

> Status does not automatically convey the level of impact an issue may have.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/patterns/status-and-severity/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/patterns/status-and-severity/status-and-severity.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 『状態』（接続元・システムの現在の状態）と『深刻度』（問題の重さ）を別の概念として別の記号体系にする。互いに使い回さない。
- ライセンス: patternfly-org: MIT
- タグ: 状態,深刻度

### S053 Primer（GitHub） data-visualization.mdx

> Chart / visualization marks need to be at a 3:1 ratio with the background.
>
> We don't currently support the creation of new:
> - Donut charts
> - Sparklines
>
> Stacked bar charts and progress bars should have a high contrast divider line between each segment.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/ui-patterns/data-visualization/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/ui-patterns/data-visualization.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 図のマークは背景に対し 3:1。積み上げ棒と進捗バーは区切りに高コントラストの線を入れる。色の識別が難しい組（青と紫）への対処としても有効、と述べる。 ／ GitHub の Primer は、サポートする図の一覧に『Bar・Line・Area・Progress bars』を挙げ、『新規には作らない』図として Donut と Sparklines を挙げる。これは Primer 自身の対応範囲の記述で、表の中の図を避ける設計上の勧めではなく、理由も原文に無い。『Primer は表の中の図を勧めない』とは読まない。
- ライセンス: primer/design: MIT
- タグ: 視覚化,色,数値 ／ 表の中の図,sparkline,色

### S054 GOV.UK Design System index.md

> So start with the smallest number of statuses you think might work, then add more if your user research shows there’s a need for them.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design-system.service.gov.uk/components/tag/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/tag/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 状態の種類は最小から始める。多いほど利用者は覚えられない。1 種類だけ（『完了』のみ）でもよい（タグが無い＝未完了と読める）。
- ライセンス: govuk-design-system: MIT（Crown copyright）
- タグ: 状態,取捨

### S055 GOV.UK Design System index.md

> Research from multiple teams found that some users perceived these as buttons and tried to click on them.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design-system.service.gov.uk/components/tag/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/tag/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 研究に基づく変更: 濃い背景＋白文字のタグをボタンと誤認する利用者がいたため、薄い背景＋濃い文字に変更。大文字・太字は長い文で読みにくいという調査も理由。
- ライセンス: govuk-design-system: MIT（Crown copyright）
- タグ: 状態,調査

### S056 デジタル庁デザインシステムβ版「チップラベル」

> チップラベルの色は視覚的な区別を助けますが、色だけで意味を伝えないでください。必ずテキストで状態や分類を明示してください。
> チップラベルの色は視覚的な区別を助けますが、多くの色を使いすぎると逆に識別しにくくなります。

- 媒体・日付: デジタル庁デザインシステムβ版 v2.18.2、ページ更新 2026-09-09
- URL: https://design.digital.go.jp/dads/components/chip-label/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: デジタル庁デザインシステムの出典記載の規定（利用上の注意事項）に従い、出典を示して短く引用する。編集・加工はしない。
- 要旨: 状態や分類を示すラベルは、色だけに頼らず必ず文字で状態を書き、色数を増やしすぎない。申請の状態（受付中・審査中・完了）が使用例として挙がっている。
- 使いどころ: 状態ラベルの色の使い方。S263 と同じ方針

### S057 Page Laubheimer（Nielsen Norman Group）

> Dashboards are focused on a single task: communicating critical information.

- 媒体・日付: NN/g「Dashboards: Making Charts and Graphs Easier to Understand」, 2017-06-18
- URL: https://www.nngroup.com/articles/dashboards-preattentive/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ポータルとの区別。何でも載せるダッシュボードへの批判の根拠。

### S058 Page Laubheimer（Nielsen Norman Group）

> Operational dashboards aim to impart critical information quickly to users as they are engaged in time-sensitive tasks.

- 媒体・日付: NN/g「Dashboards: Making Charts and Graphs Easier to Understand」, 2017-06-18
- URL: https://www.nngroup.com/articles/dashboards-preattentive/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 運用型と分析型の区別。同記事は分析型を「さらなる調査の要否を知らせるもの」と位置づける。

### S059 Page Laubheimer（Nielsen Norman Group）

> unlike length, people do not perceive different colors as being in a particular order, so color should not be used to communicate information about quantitative values or magnitude.

- 媒体・日付: NN/g「Dashboards: Making Charts and Graphs Easier to Understand」, 2017-06-18
- URL: https://www.nngroup.com/articles/dashboards-preattentive/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 量は長さ・位置で、色は区別（カテゴリ）に。状態の色の使い方の根拠。色覚の割合などの数値は本文を参照（4.5%・約 8% 対 0.5% と記事が書く）。

### S060 Carbon（IBM） patterns/status-indicator-pattern（色の意味）

> Typically, red represents danger or error, orange represents a serious warning, yellow represents a regular warning, green represents normal or success, and blue represents passive notifications, usually involving additional information and workflow progress.
>
> Gray indicates drafts or jobs that haven’t been started, and purple indicates outliers or undefined statuses.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/status-indicators
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/status-indicator-pattern/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Carbon の状態色（赤・橙・黄・緑・青の 5 色＋灰・紫）。『serious warning（橙）』と『regular warning（黄）』を分け、段階を 3 つ以上持たせる例。紫は外れ値・未定義と割り当てる。IBM の製品の既定。
- ライセンス: carbon-website: Apache-2.0
- タグ: 状態,色

### S061 Carbon（IBM） patterns/status-indicator-pattern（色だけでは足りない）

> Relying solely on color to convey status is insufficient, especially for users with color vision deficiencies
>
> As a result, status indicators should rely on at least two of the following elements: color, shape, or symbol.
>
> If the contrast is sufficient, even in grayscale, users should still be able to differentiate statuses without relying solely on color.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/status-indicators
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/status-indicator-pattern/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 色・形・記号のうち 2 つ以上を使う。灰色に落としても区別できるかが点検の方法になる。S051 は『要素 4 つのうち 3 つ以上』と述べ、同じ文書内で数え方が違う（S051 の備考と合わせて読む）。
- ライセンス: carbon-website: Apache-2.0
- タグ: 状態,色,形,アクセシビリティ

### S062 Carbon（IBM） patterns/status-indicator-pattern（差分の印）

> They are especially useful for monitoring differences in large sets of statistics, where more complex indicators might be too distracting.
>
> Color is optional in these situations as long as the value has either a "+" or "-" in front of it, a chevron icon, or an arrow icon. Unless the data involves temperature, positive values are represented by the green spectrum and negative values are represented by the red spectrum.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/status-indicators
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/status-indicator-pattern/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 増減は符号・山形・矢印のどれかを必ず付け、色は任意。『増えた＝緑』は温度のような例外がある、と原文が例外を述べる（増えると悪い指標では逆になる点は原文に無く、本 skill の注意）。
- ライセンス: carbon-website: Apache-2.0
- タグ: 比較,増減,色

### S063 Aurora Harley（Nielsen Norman Group）「6 Visual Indicators to Differentiate Items in a List」

> Users are roughly 37% faster at finding items within a list on a web page when visual indicators vary both in color and icon compared to text alone.
>
> If choosing between using color or an icon, icons with strong information scent perform better than color alone.
>
> Text only was 57% slower than the best performing condition, which varied both the color and the icon of the visual indicators within the same pair.

- 媒体・日付: NN/g 2016-08-07、取得 2026-11-16
- URL: https://www.nngroup.com/articles/visual-indicators-differentiators/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 96 人・モバイルの一覧と株価表でのクリックテスト。色だけの区別より、アイコンのほうが速く、色＋アイコンが最速。『文字だけで区別』が最も遅い。対象は一覧内の印の探しやすさで、状態の理解や PC の業務画面ではない点に注意。
- タグ: 状態,色,アイコン,実験

### S064 W3C（WCAG 2.2 Understanding）

> Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.

- 媒体・日付: Understanding SC 1.4.1 Use of Color
- URL: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-dataviz S60。色だけで伝えないという達成基準（A）。元の備考: 色だけで意味を伝えない、という達成基準

### S065 W3C（WCAG 2.2 Understanding）

> The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s)

- 媒体・日付: Understanding SC 1.4.11 Non-text Contrast
- URL: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-dataviz S61。状態の印・図の要素は隣接色に 3:1 以上。元の備考: UI 部品・必要なグラフィックは隣接色に対して 3:1 以上
