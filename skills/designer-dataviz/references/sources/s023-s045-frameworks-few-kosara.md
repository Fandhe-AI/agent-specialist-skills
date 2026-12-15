# designer-dataviz 出典台帳: Shneiderman・Heer・Munzner・Few・Kosara（S23〜S45）

[sources.md](../sources.md) から分けた台帳の一部。S23〜S45 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S23 Ben Shneiderman

> overview first, zoom and filter, then details on demand

- 媒体・日付: Shneiderman「The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations」1996（著者サイトの PDF）
- URL: https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 情報探索マントラ。ダッシュボードの階層（概要 → 絞り込み → 詳細）の根拠。PDF は OCR 由来で一部に誤字がある

### S24 Ben Shneiderman

> seven tasks (overview, Zoom, filter, details-on-demand, relate, history, and extracts)

- 媒体・日付: Shneiderman「The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations」1996（著者サイトの PDF。OCR 由来の誤字あり）
- URL: https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 7 つのタスク（OCR のまま。zoom の大文字は OCR 由来の可能性）

### S25 Jeffrey Heer, Michael Bostock

> Inspired by Bertin’s [2] systematic treatment of visual variables, researchers in cartography [19, 27], statistics [7], and computer science [21] have derived perceptually-motivated rankings of the effectiveness

- 媒体・日付: Heer & Bostock「Crowdsourcing Graphical Perception」CHI 2010（Stanford の公開 PDF）
- URL: https://vis.stanford.edu/files/2010-MTurk-CHI.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Bertin・Cleveland & McGill・Mackinlay の系譜を 1 文で示す。ランキングの中身は引用しない

### S26 Jeffrey Heer, Michael Bostock

> subjects in Cleveland & McGill’s [7] seminal study were shown charts and asked to compare the values of two marks by estimating what percentage the smaller value was of the larger.

- 媒体・日付: Heer & Bostock「Crowdsourcing Graphical Perception」CHI 2010（Stanford の公開 PDF）
- URL: https://vis.stanford.edu/files/2010-MTurk-CHI.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Cleveland & McGill 1984 の実験手続き（2 つの値の比を推定させる）の Heer & Bostock による要約

### S27 Jeffrey Heer, Michael Bostock

> we replicated Cleveland & McGill’s [7] classic study (Exp. 1A) of proportionality estimates across spatial encodings (position, length, angle)

- 媒体・日付: Heer & Bostock「Crowdsourcing Graphical Perception」CHI 2010（Stanford の公開 PDF）
- URL: https://vis.stanford.edu/files/2010-MTurk-CHI.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Heer & Bostock が位置・長さ・角度の判断を再現した。円グラフの角度判断が位置・長さの判断の仲間として扱われた

### S28 Jeffrey Heer, Michael Bostock

> Our results demonstrate that crowdsourced perception experiments are viable and contribute new insights for visualization design.

- 媒体・日付: Heer & Bostock「Crowdsourcing Graphical Perception」CHI 2010（Stanford の公開 PDF）の要旨
- URL: https://vis.stanford.edu/files/2010-MTurk-CHI.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: クラウドソーシングで知覚実験を再現できるという主張。知覚研究の現代的な検証法の根拠

### S29 Tamara Munzner

> The output from a level above is input to the level below, bringing attention to the design challenge that an upstream error inevitably cascades to all downstream levels.

- 媒体・日付: Munzner「A Nested Model for Visualization Design and Validation」IEEE TVCG 2009（要旨）
- URL: https://www.cs.ubc.ca/labs/imager/tr/2009/NestedModel/NestedModel.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 上流（課題・データの理解）の誤りは下流（エンコーディング）へ連鎖する。図表を選ぶ前に課題を確かめる根拠

### S30 Tamara Munzner

> We present a nested model for the visualization design and validation with four layers: characterize the task and data in the vocabulary of the problem domain, abstract into operations and data types, design visual encoding and interaction techniques, and create algorithms to execute techniques efficiently.

- 媒体・日付: Munzner「A Nested Model for Visualization Design and Validation」IEEE TVCG 2009（要旨）
- URL: https://www.cs.ubc.ca/labs/imager/tr/2009/NestedModel/NestedModel.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 4 つの層（課題とデータの特徴づけ・抽象化・エンコーディングと操作・アルゴリズム）

### S31 Tamara Munzner（書籍の公式ページ）

> Ch 1. What's Vis, and Why Do It? Ch 2. What: Data Abstraction Ch 3. Why: Task Abstraction Ch 4. Analysis: Four Levels for Validation Ch 5. Marks and Channels Ch 6. Rules of Thumb

- 媒体・日付: Munzner「Visualization Analysis and Design」（CRC Press, 2014）の公式ページの章立て
- URL: https://www.cs.ubc.ca/~tmm/vadbook/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 章立ての一覧（原文は並んだ見出し）。What（データ）・Why（課題）・Marks and Channels・Map Color の章の存在確認。本文の逐語は書籍・未照合

### S32 Tamara Munzner（書籍の公式ページ）

> Figures : 113 total. All diagrams in PDF format for download. Free to use with attribution (CC-BY-4.0 license).

- 媒体・日付: Munzner『Visualization Analysis and Design』（CRC Press, 2014）の公式ページ（図版の利用条件）
- URL: https://www.cs.ubc.ca/~tmm/vadbook/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 図版は帰属表示つきで再利用可（CC BY 4.0）という記述

### S33 Stephen Few

> A dashboard is a visual display of the most important information needed to achieve one or more objectives, consolidated and arranged on a single screen so the information can be monitored at a glance.

- 媒体・日付: Few「Common Pitfalls in Dashboard Design」2006-02（定義は 2004-03 の Intelligent Enterprise「Dashboard Confusion」の再掲と本文が述べる）
- URL: http://www.perceptualedge.com/articles/Whitepapers/Common_Pitfalls.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ダッシュボードの定義。「一画面・一目」が要件

### S34 Stephen Few

> Splitting the big picture into a series of separate small pictures is a mistake when seeing the big picture is worthwhile.

- 媒体・日付: Few「Common Pitfalls in Dashboard Design」2006-02（公開 PDF。Pitfall 1 の本文）
- URL: http://www.perceptualedge.com/articles/Whitepapers/Common_Pitfalls.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 画面を分割して全体を見えなくする失敗

### S35 Stephen Few

> Of all the graphs that play major roles in the lexicon of quantitative communication, however, the pie chart is by far the least effective.

- 媒体・日付: Few「Save the Pies for Dessert」Visual Business Intelligence Newsletter 2007-08
- URL: http://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 円グラフへの批判（Few の評価。研究結果の要約ではない）

### S36 Stephen Few

> The primary strength of a pie chart is the fact that the message “part-to-whole relationship” is built right into it in an obvious way.

- 媒体・日付: Few「Save the Pies for Dessert」Visual Business Intelligence Newsletter 2007-08
- URL: http://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Few 自身が認める円グラフの強み（部分と全体の関係が構造に組み込まれている）

### S37 Stephen Few

> Regardless, the fact remains that a comparison of two sets of summed parts is rare in the real world. But, by all means, should you ever need to display data for this purpose, a pie chart would serve you well. Otherwise, save the pies for dessert.

- 媒体・日付: Few「Save the Pies for Dessert」Visual Business Intelligence Newsletter 2007-08
- URL: http://www.perceptualedge.com/articles/visual_business_intelligence/save_the_pies_for_dessert.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 円グラフが有効になりうる唯一の例外として、複数の部分の合計の比較を挙げ、それは実務では稀だと述べる

### S38 Stephen Few

> Today, I can’t think of a single case when there isn’t a better solution than a graph with a dual-scaled axis.
>
> Visual Business Intelligence Newsletter March 2008

- 媒体・日付: Few「Dual-Scaled Axes in Graphs: Are They Ever the Best Solution?」2008-03
- URL: http://www.perceptualedge.com/articles/visual_business_intelligence/dual-scaled_axes.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 二軸グラフに「これより良い解がない場合を思いつかない」という立場。追記行: 刊行の年月（2008 年 3 月）

### S39 Stephen Few

> I considered graphs with two quantitative scales on a single axis (either X or Y) a viable option.
>
> In 2004, when I wrote the book Show Me the Numbers, and even more recently when I wrote Information Dashboard Design, I considered graphs with two quantitative scales on a single axis (either X or Y) a viable option.

- 媒体・日付: Few「Dual-Scaled Axes in Graphs: Are They Ever the Best Solution?」2008-03
- URL: http://www.perceptualedge.com/articles/visual_business_intelligence/dual-scaled_axes.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Few 自身が 2004 年の著書の時点では二軸を有力な選択肢と考えていた、という立場の変化。追記行: 2004 年の著書の時点という年

### S40 Stephen Few

> The bullet graph was developed to replace the meters and gauges that are often used on dashboards.

- 媒体・日付: Few「Bullet Graph Design Specification」改訂 2013-10-10
- URL: http://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ゲージ・メーターの代替としての bullet graph

### S41 Stephen Few

> Its linear design not only gives it a small footprint, but also supports more efficient reading than radial meters.

- 媒体・日付: Few「Bullet Graph Design Specification」改訂 2013-10-10
- URL: http://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 直線の設計が小さな面積で読み取りやすい、という主張（実験結果の引用ではない）

### S42 Stephen Few

> the universe of quantitative messages (the focus of this article) can be boiled down to seven quantitative message types.

- 媒体・日付: Few「Eenie, Meenie, Minie, Moe: Selecting the Right Graph for Your Message」2004-09-18
- URL: http://www.perceptualedge.com/articles/ie/the_right_graph.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 量的メッセージを 7 類型に分けて図を選ぶ方式（Few の整理）

### S43 Robert Kosara

> These three studies clearly show that we do not read pie charts by angle.

- 媒体・日付: eagereyes「An Illustrated Tour of the Pie Chart Study Results」2016-06-28
- URL: https://eagereyes.org/blog/2016/an-illustrated-tour-of-the-pie-chart-study-results
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 円グラフは角度で読まれていない、という研究者の結論。「角度が読みにくいから円グラフは悪い」という説明の根拠を弱める

### S44 Robert Kosara

> To be clear, these studies say nothing about the suitability of pie charts.

- 媒体・日付: eagereyes「An Illustrated Tour of the Pie Chart Study Results」2016-06-28
- URL: https://eagereyes.org/blog/2016/an-illustrated-tour-of-the-pie-chart-study-results
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 同じ研究が円グラフの適否については何も述べていない、という本人の限定

### S45 Robert Kosara

> What we did find, however, is that the donut chart is no worse than the pie chart.

- 媒体・日付: eagereyes「An Illustrated Tour of the Pie Chart Study Results」2016-06-28
- URL: https://eagereyes.org/blog/2016/an-illustrated-tour-of-the-pie-chart-study-results
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ドーナツは円グラフより悪くないという結果
