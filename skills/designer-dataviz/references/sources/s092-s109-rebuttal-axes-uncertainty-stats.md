# designer-dataviz 出典台帳: Tufte への反論と軸の研究・折れ線・不確実性・統計（S92〜S109）

[sources.md](../sources.md) から分けた台帳の一部。S92〜S109 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S92 Scott Bateman ほか

> We found that people’s accuracy in describing the embellished charts was no worse than for plain charts, and that their recall after a two-to-three-week gap was significantly better.

- 媒体・日付: Bateman et al.「Useful Junk?」CHI 2010（要旨。MIT 授業サイトの PDF 写し）
- URL: https://vis.csail.mit.edu/classes/6.859/readings/pdfs/Bateman-UsefulJunk.pdf
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 装飾つきチャートの解釈の正確さは劣らず、2〜3 週後の再生は有意に良かった。Tufte 流への主要な実験的反論（ただし要旨が自ら慎重さを述べる）

### S93 Scott Bateman ほか

> Although we are cautious about recommending that all charts be produced in this style, our results question some of the premises of the minimalist approach to chart design.

- 媒体・日付: Bateman et al.「Useful Junk?」CHI 2010（要旨。MIT 授業サイトの PDF 写し）
- URL: https://vis.csail.mit.edu/classes/6.859/readings/pdfs/Bateman-UsefulJunk.pdf
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 全面的な推奨ではなく、ミニマリズムの前提への疑問にとどまる、という著者の限定

### S94 Scott Bateman ほか

> One could imagine that in some safety-critical systems, such as those used by flight control systems, limiting the presentation to the salient information

- 媒体・日付: Bateman et al.「Useful Junk?」CHI 2010（考察。MIT 授業サイトの PDF 写し）
- URL: https://vis.csail.mit.edu/classes/6.859/readings/pdfs/Bateman-UsefulJunk.pdf
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 安全上重要な場面では余計な情報を絞るほうが望ましい場合がある、という著者の留保

### S95 Michelle Borkin ほか

> discovered that observers are consistent in which visualizations they find memorable and forgettable.

- 媒体・日付: Borkin et al.「What Makes a Visualization Memorable?」IEEE TVCG（InfoVis 2013）、Harvard VCG の論文ページの要旨
- URL: https://vcg.seas.harvard.edu/publications/20130101-what-makes-a-visualization-memorable
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 観察者は何が記憶に残るかについて一貫している

### S96 Michelle Borkin ほか

> We find intuitive results (e.g., attributes like color and the inclusion of a human recognizable object enhance memorability) and less intuitive results (e.g., common graphs are less memorable than unique visualization types

- 媒体・日付: Borkin et al.「What Makes a Visualization Memorable?」IEEE TVCG（InfoVis 2013）、Harvard VCG の論文ページの要旨
- URL: https://vcg.seas.harvard.edu/publications/20130101-what-makes-a-visualization-memorable
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 色と人が認識できるオブジェクトは記憶性を高め、一般的なグラフは独自の型より記憶に残りにくい

### S97 Michael Correll, Enrico Bertini, Steven Franconeri

> Bar charts with y-axes that don’t begin at zero can visually exaggerate effect sizes. However, advice for whether or not to truncate the y-axis can be equivocal for other visualization types.

- 媒体・日付: Correll, Bertini & Franconeri「Truncating the Y-Axis: Threat or Menace?」arXiv:1907.02035v2（2020-01-08）要旨（arXiv の著者表示は 3 名。PDF の見出しは 2 名分のみ）
- URL: https://arxiv.org/pdf/1907.02035
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 棒グラフの切り詰めは効果を誇張するが、他の図では助言が一様でない

### S98 Michael Correll, Enrico Bertini, Steven Franconeri

> We find that the subjective impact of axis truncation is persistent across visualizations designs, even for designs with explicit visual cues that indicate truncation has taken place.

- 媒体・日付: Correll, Bertini & Franconeri「Truncating the Y-Axis: Threat or Menace?」arXiv:1907.02035v2（2020-01-08）要旨（arXiv の著者表示は 3 名。PDF の見出しは 2 名分のみ）
- URL: https://arxiv.org/pdf/1907.02035
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 切り詰めの主観的影響は、切り詰めを示す手がかりがあっても残る

### S99 Michael Correll, Enrico Bertini, Steven Franconeri

> We suggest that designers consider the scale of the meaningful effect sizes and variation they intend to communicate, regardless of the visual encoding.

- 媒体・日付: Correll, Bertini & Franconeri「Truncating the Y-Axis: Threat or Menace?」arXiv:1907.02035v2（2020-01-08）要旨（arXiv の著者表示は 3 名。PDF の見出しは 2 名分のみ）
- URL: https://arxiv.org/pdf/1907.02035
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 意味のある効果量の尺度を考慮する、という著者の提案

### S100 Jeffrey Heer, Maneesh Agrawala

> Cleveland proposes an optimization technique for computing the aspect ratio such that the average absolute orientation of line segments in the chart is equal to 45 degrees.

- 媒体・日付: Heer & Agrawala「Multi-Scale Banking to 45°」IEEE TVCG 12(5), 2006（要旨）
- URL: https://vis.stanford.edu/files/2006-Banking-InfoVis.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 折れ線の縦横比を線分の平均傾きが 45 度になるよう決める Cleveland の手法（banking to 45°）

### S101 Michael Correll, Michael Gleicher

> We suggest the use of gradient plots (which use transparency to encode uncertainty) and violin plots (which use width) as better alternatives for inferential tasks than bar charts with error bars.

- 媒体・日付: Correll & Gleicher「Error Bars Considered Harmful」IEEE TVCG 20(12), 2142-2151, 2014-12（PMC 掲載の著者原稿）要旨
- URL: https://pmc.ncbi.nlm.nih.gov/articles/PMC6214189/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 誤差バーより gradient plot・violin plot が推論課題に向くという実験に基づく提案

### S102 Jessica Hullman, Paul Resnick, Eytan Adar

> Many visual depictions of probability distributions, such as error bars, are difficult for users to accurately interpret.

- 媒体・日付: Hullman et al.「Hypothetical Outcome Plots」PLOS ONE 10(11)（2015-11-16、CC BY）
- URL: https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0142444&type=printable
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 誤差バーなど確率分布の静的な図は正確に解釈しにくい

### S103 Jessica Hullman, Paul Resnick, Eytan Adar

> HOPs enables viewers to infer properties of the distribution using mental processes like counting and integration.

- 媒体・日付: Hullman et al.「Hypothetical Outcome Plots」PLOS ONE 10(11)（2015-11-16、CC BY）
- URL: https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0142444&type=printable
- 取得日: 2026-11-15
- 検証区分: A
- 備考: アニメーションで個々の抽出を見せる HOP は、数える・積分するという心的過程で分布を推論させる

### S104 米国 National Hurricane Center（NOAA）

> The cone represents the probable track of the center of a tropical cyclone, and is formed by enclosing the area swept out by a set of circles (not shown) along the forecast track

- 媒体・日付: NHC「Definition of the NHC Track Forecast Cone」（2026 年版の半径表を含むページ）
- URL: https://www.nhc.noaa.gov/aboutcone.shtml
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 予報円（cone）が表すのは中心の進路の確からしさで、影響範囲ではない

### S105 米国 National Hurricane Center（NOAA）

> The size of each circle is set so that two-thirds of historical official forecast errors over a 5-year sample fall within the circle.

- 媒体・日付: NHC「Definition of the NHC Track Forecast Cone」（2026 年版の半径表を含むページ）
- URL: https://www.nhc.noaa.gov/aboutcone.shtml
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 円の大きさは過去 5 年の予報誤差の 2/3 が入るように決めている。区間の確率（約 67 %）の根拠を図の注記に書く例

### S106 Justin Matejka, George Fitzmaurice

> Anscome’s Quartet [1] is a set of four distinct datasets each consisting of 11 (x,y) pairs where each dataset produces the same summary statistics (mean, standard deviation, and correlation) while producing vastly different plots

- 媒体・日付: Matejka & Fitzmaurice「Same Stats, Different Graphs」CHI 2017（Autodesk Research の PDF。原文の綴り Anscome’s のまま）
- URL: https://damassets.autodesk.net/content/dam/autodesk/research/publications-assets/pdf/same-stats-different-graphs.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Anscombe の 4 組が同じ要約統計量で異なる図を作ることの説明

### S107 F. J. Anscombe（Autodesk Research のページが引用）

> make both calculations and graphs. Both sorts of output should be studied; each will contribute to understanding.

- 媒体・日付: Autodesk Research「Same Stats, Different Graphs」のページが、Anscombe 1973 から引用
- URL: https://www.research.autodesk.com/publications/same-stats-different-graphs/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Anscombe 1973 本文の一次照合は未実施（JSTOR は取得できず、公開 PDF は画像のみ）。引用の前後の省略記号に注意

### S108 Alberto Cairo（Autodesk Research のページが引用）

> never trust summary statistics alone; always visualize your data.

- 媒体・日付: Autodesk Research「Same Stats, Different Graphs」のページが Cairo の標語として引用
- URL: https://www.research.autodesk.com/publications/same-stats-different-graphs/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Datasaurus の標語。Cairo 本人の一次ページは未取得。ページ側の綴りは "Albert Cairo"

### S109 Autodesk Research（ページの地の文）

> Recently, Albert Cairo created the Datasaurus dataset which urges people to “never trust summary statistics alone; always visualize your data.” While the data exhibits normal-seeming statistics, plotting the data reveals a picture of a dinosaur.

- 媒体・日付: Autodesk Research「Same Stats, Different Graphs」のページ（地の文）
- URL: https://www.research.autodesk.com/publications/same-stats-different-graphs/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: Datasaurus Dozen が Cairo の Datasaurus から着想された、というページの説明
