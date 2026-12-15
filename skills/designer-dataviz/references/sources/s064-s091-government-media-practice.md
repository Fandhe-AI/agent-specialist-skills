# designer-dataviz 出典台帳: 政府・組織・報道の実務指針（S64〜S91）

[sources.md](../sources.md) から分けた台帳の一部。S64〜S91 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S64 Analysis Function（英国政府）

> Do not break the numerical axis on bar charts

- 媒体・日付: Analysis Function「Data visualisation: charts」公開 2022-05-19
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 棒グラフで数値軸を 0 から始めない（途中で切る）ことを避ける指針。引用は節の見出し。理由は S126 の文

### S65 Analysis Function（英国政府）

> If starting the numerical axis at zero stops you from telling the story clearly, consider an alternative chart, such as a Cleveland dot plot

- 媒体・日付: Analysis Function「Data visualisation: charts」公開 2022-05-19
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 0 からでは差が見えないときは別のグラフ（ドットプロット）を検討する

### S66 Analysis Function（英国政府）

> Pie charts should only be used when: there are five categories or fewer the categories sum to a meaningful whole (you can combine categories when appropriate, but never remove a category from the ‘whole’) there is a dominant category (if several categories are a similar size, use a bar chart instead)

- 媒体・日付: Analysis Function「Data visualisation: charts」公開 2022-05-19
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 円グラフを使う条件（5 区分以下・意味のある全体・突出した区分）を政府の指針が明記。原文は 3 項目の箇条書きで、引用は項目を連結したもの

### S67 Analysis Function（英国政府）

> Avoiding using legends unless necessary. This is because legends use colour to match labels to data. This fails accessibility success criterion 1.4.1
>
> In line charts legends can be avoided by labelling the lines directly.

- 媒体・日付: Analysis Function「Data visualisation: charts」公開 2022-05-19（折れ線グラフの節。原文の綴りのまま）
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 凡例を避け、線の末尾に直接ラベルを置く。理由は WCAG 1.4.1。追記行: 折れ線では線を直接ラベルすれば凡例を避けられるという同ページの記述

### S68 Analysis Function（英国政府）

> If you cannot write down the message your chart is giving in a few sentences, you should think again about the chart you have chosen.

- 媒体・日付: Analysis Function「Data visualisation: charts」公開 2022-05-19（Choosing the right chart の節）
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 図表を選ぶ前に、伝えたいメッセージを数文で書けるかを確かめる

### S69 Analysis Function（英国政府）

> It is easier to work out what is happening in each category when small multiples are used.
>
> If you use stacked bars for data that isn’t part-to-whole, avoid using them for data where some categories have negative values. Try a small multiples chart instead.

- 媒体・日付: Analysis Function「Data visualisation: charts」公開 2022-05-19
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 積み上げ棒より small multiples のほうが各区分の動きを読みやすいという指針。追記行: small multiples が勧められる文脈（積み上げ棒に負の値を含む場合）

### S70 Analysis Function（英国政府）

> Avoid shaded backgrounds, unnecessary borders, patterns, textures, shadows, 3D shapes, unnecessary data markers and thick or dark gridlines.

- 媒体・日付: Analysis Function「Accessible charts: a checklist of the basics」2023-05-02
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/charts-a-checklist/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: チャートの装飾（背景・枠・3D・太い格子線）を避ける指針

### S71 Analysis Function（英国政府）

> Make sure all text is horizontal.

- 媒体・日付: Analysis Function「Accessible charts: a checklist of the basics」2023-05-02
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/charts-a-checklist/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 軸ラベルを水平にする（入らなければ転置する）

### S72 Analysis Function（英国政府）

> Dashboards are not good at explaining what’s happening in the data and users may have to discover insights for themselves.

- 媒体・日付: Analysis Function「Data visualisation: building and managing dashboards」
- URL: https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-building-and-managing-dashboards/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ダッシュボードは「何が起きているか」の説明に向かず、利用者が自分で洞察を見つけることになる、という政府の注意

### S73 Frank Donnarumma（ONS Digital）

> We would see it as a glaring mistake to say “10 is bigger than 100” in writing, yet with dual axis charts we often say this visually.

- 媒体・日付: ONS Digital Blog「Dueling with axis: the problems with dual axis charts」2019-07-03
- URL: https://digitalblog.ons.gov.uk/2019/07/03/dueling-with-axis-the-problems-with-dual-axis-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 二軸グラフが文章でいえば「10 は 100 より大きい」と言うのに等しい、という比喩

### S74 Frank Donnarumma（ONS Digital）

> Manipulating the axis on a line chart can be a reasonable thing to do.

- 媒体・日付: ONS Digital Blog「Dueling with axis: the problems with dual axis charts」2019-07-03
- URL: https://digitalblog.ons.gov.uk/2019/07/03/dueling-with-axis-the-problems-with-dual-axis-charts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 折れ線グラフでの軸の操作は妥当な場合があるという留保

### S75 Lisa Charlotte Muth（Datawrapper）

> We believe that charts with two different y-axes (also called double Y charts, dual-axis charts, dual-scale data charts, or superimposed charts) make it hard for most people to intuitively make right statements about two data series.
>
> Here we will present four of them: Creating two charts, indexed charts, labeling and connected scatterplots.

- 媒体・日付: Datawrapper Blog「Why not to use two axes, and what to use instead」2018-05-08（2026-07 に冒頭へ追記あり）
- URL: https://www.datawrapper.de/blog/dualaxis
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 二軸グラフへの批判の中心主張。追記行: 代替案（2 つの図・指数化・直接ラベル・接続散布図）の列挙

### S76 Lisa Charlotte Muth（Datawrapper）

> But all the issues this original article pointed out are still valid.
>
> As of July 2026, users on a Business plan can build dual-axis charts in Datawrapper
>
> A general audience is indeed likely to misread dual-axis charts, for all the reasons explained here

- 媒体・日付: Datawrapper Blog「Why not to use two axes, and what to use instead」2018-05-08 の冒頭に 2026-07 に追記された注記
- URL: https://www.datawrapper.de/blog/dualaxis
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Datawrapper は 2026-07 に Business プランで二軸を提供した一方、元の批判は有効としている。立場が動いたことの確認。追記行: 2026-07 の時点と、一般の読み手が読み誤りやすいという同記事の記述

### S77 Lisa Charlotte Muth（Datawrapper）

> We've learned that in some cases, dual-axis charts really are the best way to show the data
>
> Edit, July 2026: We originally published this article in May 2018 to explain why you couldn't create dual-axis charts in Datawrapper. Since then, we've changed our minds.
>
> and that people who've learned to read them correctly (in financial services, for example) aren't misled by them. In fact, they find them incredibly useful.

- 媒体・日付: Datawrapper Blog「Why not to use two axes, and what to use instead」2018-05-08 の冒頭に 2026-07 に追記された注記
- URL: https://www.datawrapper.de/blog/dualaxis
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 金融など読み方を学んだ読者には有効という見直し。追記行: 2026-07 の追記であることと元の公開（2018 年）、読み方を学んだ読み手にとって有用だという同記事の記述

### S78 Lisa Charlotte Muth（Datawrapper）

> Aligning axis scales means making sure that both axes “grow” at the same rate.
>
> To make trends more comparable, consider indexed charts.
>
> If you start one axis at zero, start the other one at zero, too.
>
> July 23rd, 2026 What to consider when creating dual-axis charts

- 媒体・日付: Datawrapper Blog「What to consider when creating dual-axis charts」2026-07-23
- URL: https://www.datawrapper.de/blog/dual-axis-charts-guide
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 二軸を使うなら目盛りの伸び率をそろえる、という実務ルール。追記行: 指数化の推奨と、一方の軸が 0 起点ならもう一方も 0 起点にするという同記事の記述、公開日（2026-07-23）

### S79 Datawrapper

> Truncated y-axes in column charts and bar charts are considered deceptive and misleading.
>
> This article explains why you can't set the minimum range of your column and bar charts to something greater than zero.
>
> For example, you can calculate the differences between the bars/columns.

- 媒体・日付: Datawrapper Docs「Why our column and bar charts start at zero (or below)」
- URL: https://www.datawrapper.de/docs/why-our-column-and-bar-charts-start-at-zero
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 棒グラフの 0 始まりを製品の仕様として強制する立場。追記行: 棒・柱の最小値を 0 より大きく設定できない仕様であるという同ページの説明と、切り詰めの代替（差を計算する）

### S80 Lisa Charlotte Muth（Datawrapper）

> Choropleth maps work best for relative data. It would not be useful to map the absolute number of unemployed people in each county, since we can’t compare that data without knowing the counties’ population.

- 媒体・日付: Datawrapper Blog「What to consider when creating choropleth maps」2018-03-21
- URL: https://www.datawrapper.de/blog/choroplethmaps
- 取得日: 2026-11-15
- 検証区分: A
- 備考: コロプレスは率・割合に向き、人数そのものには向かない

### S81 Lisa Charlotte Muth（Datawrapper）

> Choropleth maps show us how much geographic area is affected.

- 媒体・日付: Datawrapper Blog「What to consider when creating choropleth maps」2018-03-21
- URL: https://www.datawrapper.de/blog/choroplethmaps
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 色が表すのは「面積」の広がりで、人口の多さではない

### S82 Lisa Charlotte Muth（Datawrapper）

> Pie charts work best if you only have a few values – five max.

- 媒体・日付: Datawrapper Blog「What to consider when creating pie charts」2018-01-03
- URL: https://www.datawrapper.de/blog/pie-charts
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 円グラフは値が 5 つまで

### S83 Data Visualisation Guide（EU 公式）

> But when the scale does not start at zero, the lengths of the bars are not proportional anymore to the numbers they are supposed to represent.

- 媒体・日付: data.europa.eu「Data Visualisation Guide」Starting bars at zero
- URL: https://data.europa.eu/apps/data-visualisation-guide/starting-bars-at-zero
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 0 を始点にしないと棒の長さが数値に比例しなくなる

### S84 Nigel Holmes（EU ガイドが引用）

> Tufte, in his insistence on absolute mathematical fidelity, remains trapped in ‘the world of academia’ and is insensitive to ‘the world of commerce,’ with its need to grab an audience

- 媒体・日付: data.europa.eu「Chart junk and data ink: minimalistic vs rich design」が引用する Holmes の発言
- URL: https://data.europa.eu/apps/data-visualisation-guide/chart-junk-and-data-ink-minimalistic-vs-rich-design
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Holmes 本人の一次資料は未取得。ガイドの引用経由

### S85 Data Visualisation Guide（EU 公式）

> The researchers found that the embellished charts did a better job in getting the message across, and that people had a better memory of the charts after a three week period.

- 媒体・日付: data.europa.eu「Data Visualisation Guide」Chart junk and data ink: minimalistic vs rich design（ガイド自身の要約）
- URL: https://data.europa.eu/apps/data-visualisation-guide/chart-junk-and-data-ink-minimalistic-vs-rich-design
- 取得日: 2026-11-15
- 検証区分: R
- 備考: ガイドの要約は Bateman らの要旨（S92。正確さは「劣らない」）より強い言い方になっている。原論文の主張として使わない。照合していないのは、ガイドの記述と原論文の本文との対応で、原論文の要旨・考察は S92〜S94（区分 C）で別に取得している

### S86 Jon Schwabish（PolicyViz）

> We all say, “bar charts should start at zero” when in fact we should be saying “don’t truncate your bar charts.”

- 媒体・日付: PolicyViz「On my bars don’t start at zero」2021-07-01
- URL: https://policyviz.com/2021/07/01/on-my-bars-dont-start-at-zero/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 「0 から始めよ」より「棒を切り詰めるな」が正確な規則だという主張。0 が意味を持たない尺度（1〜9 の評点など）の議論の入口

### S87 Urban Institute

> The axis in bar charts (whether vertical or horizontal) should always start at zero.

- 媒体・日付: Urban Institute Data Visualization Style Guide
- URL: https://urbaninstitute.github.io/graphics-styleguide/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 棒グラフの軸は常に 0 始まりという組織の方針。原文は「Nonzero baselines」という項目の説明文

### S88 Urban Institute

> The center of the diverging palette should always be labeled to avoid confusing the reader.

- 媒体・日付: Urban Institute Data Visualization Style Guide
- URL: https://urbaninstitute.github.io/graphics-styleguide/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 発散型パレットの中心に値を明示する

### S89 Chartability

> Chartability is a set of heuristics (testable questions) for ensuring that data visualizations, systems, and interfaces are accessible.

- 媒体・日付: Chartability 公式サイト（Frank Elavsky ほか）
- URL: https://chartability.fizz.studio/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 図表のアクセシビリティを点検するヒューリスティクス集

### S90 Financial Times Visual Journalism Team

> This is not an attempt to teach everyone how to make charts, but how to recognise the opportunities to use them effectively alongside words.

- 媒体・日付: GitHub Financial-Times/chart-doctor visual-vocabulary README
- URL: https://raw.githubusercontent.com/Financial-Times/chart-doctor/main/visual-vocabulary/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Visual Vocabulary の位置づけ（チャートの作り方ではなく、使う機会の見分け方）。ポスターと本文は FT の著作権（all rights reserved）で、中身は転載・要約しない

### S91 Financial Times

> Copyright © The Financial Times Limited, all rights reserved.

- 媒体・日付: GitHub Financial-Times/chart-doctor visual-vocabulary README の Licence の節
- URL: https://raw.githubusercontent.com/Financial-Times/chart-doctor/main/visual-vocabulary/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ライセンス表示。コード（MIT）と内容（all rights reserved）が別である点に注意
