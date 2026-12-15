# designer-dataviz 出典台帳: 引用ではない参照と W3C の文書の権利表示

[sources.md](../sources.md) から分けた台帳の一部。引用ではない参照（N01〜N23）と、W3C の文書のライセンス全文を置く。

## 引用ではない参照（事実の根拠）

書籍・有料論文など、Web に原文が無い、または取得できなかったもの。逐語の引用はしない。要旨は本 skill の言葉で、書誌情報は取得できた範囲だけ書く（取得できなかった項目は空欄でなく「未確認」と書く）。区分は「書籍・未照合」。

- N01 Edward R. Tufte, *The Visual Display of Quantitative Information*, Graphics Press（1983、第 2 版 2001）。書名・刊行年・版は S15 の公式ページによる。chartjunk の該当ページは 106-121 とサイトが示す（S16）。data-ink 比・lie factor・graphical integrity・small multiples・data-ink 最大化の定義と原則はこの書籍の内容で、定義文の逐語は未取得。ISBN・ページ数は未確認
- N02 Edward R. Tufte, *Envisioning Information*（1990）・*Visual Explanations*（1997）・*Beautiful Evidence*（2006）。S16 のページが chartjunk の関連ページとして挙げる。sparkline の章は Beautiful Evidence の 46-63 ページと、sparkline のページ（S01 の出典）が示す。本文は未取得
- N03 Jacques Bertin, *Sémiologie graphique*（原書 1967 年。出版社の紹介文による。S120）。英訳は *Semiology of Graphics*（Esri Press の版がある）。視覚変数の列挙は出典によって異なり、Esri Press の紹介文は shape・orientation・color・texture・volume・size を挙げる（S121）。位置・大きさ・明度・色・向き・形・きめという「7 変数」の列挙は、この調査では原典で確認していない。英訳版の刊行年は出典どうしで食い違う（Friendly & Wainer の序章は Semiologie Graphique に [1973] を付し、Esri Press は原書を 1967 年とする）
- N04 William S. Cleveland and Robert McGill, "Graphical Perception: Theory, Experimentation, and Application to the Development of Graphical Methods," *J. Am. Statistical Assoc.* 79:531-554, 1984（書誌は Heer & Bostock の参考文献一覧、すなわち S25 の論文による。DOI 10.2307/2288400 は検索結果の要約による）。JSTOR と Taylor & Francis のページは取得できず、抄録は未取得。実験の手続きは S26、再現は S27 が述べる。位置・長さ・角度・面積などの精度の順位は、この論文の主要な結果として広く再掲されるが、本調査では論文の本文で確認していない
- N05 Jock D. Mackinlay, "Automating the design of graphical presentations of relational information," 1986。書誌は Heer & Bostock の参考文献一覧（S25 の論文）が ACM TOG 5:110-141 とし、Munzner の 2009 年の論文の参考文献一覧は 5(2):111-141 とする（開始ページが食い違う）。ACM のページは取得できなかった（403）。expressiveness / effectiveness の定義は未取得
- N06 Tamara Munzner, *Visualization Analysis and Design*（A K Peters Visualization Series, CRC Press, 2014）。書誌と章立て（What・Why・Marks and Channels・Map Color など）は公式ページ（S31）による。expressiveness / effectiveness の原則と channel の順位は書籍の内容で、逐語は未取得
- N07 William S. Cleveland, *The Elements of Graphing Data*（Wadsworth, 1985。Bateman らの参考文献一覧による）と *Visualizing Data*（Hobart Press, 1993。Heer & Bostock の参考文献一覧による）。Analysis Function の指針が dot plot を勧める（S65）ことと、Cleveland の banking to 45 度（S100）は取得済み。書籍の本文は未取得
- N08 John W. Tukey の *Exploratory Data Analysis*（1977 年とされる）と "The Future of Data Analysis"（1962 年とされる）。出版社・巻号などの書誌は、取得した文献で確認できていない。Tukey の考え方は Friendly & Wainer の要約（S113）が述べる。1962 年の論文は Project Euclid が取得できず（本文なし）、書籍も未取得
- N09 F. J. Anscombe, "Graphs in Statistical Analysis," *The American Statistician* 27(1), 17-21, 1973（Autodesk の論文の参考文献一覧による）。公開された PDF は画像のみで文字を抽出できなかった。Autodesk の論文（S106）が 4 組の性質を説明し、1 文が Autodesk のページ経由で引かれている（S107）。原論文の本文は未取得
- N10 Stephen Few, *Show Me the Numbers*（2004）と *Information Dashboard Design*（2006）。S39 の記事が両書に触れる。書籍の本文は未取得。PDF の記事は S33 以降
- N11 Colin Ware, *Information Visualization: Perception for Design*（Morgan-Kaufmann, 第 2 版 2004。Heer & Bostock の参考文献一覧による）、Healey & Enns, "Attention and Visual Memory in Visualization and Computer Graphics," *IEEE TVCG* 18(7), 2012（書誌は検索結果の要約による）。前注意処理（preattentive processing）の時間や特徴の一覧は、どちらも本文を取得できていない。Healey & Enns の PDF は、検索結果が示す NCSU・UBC の URL がどちらも取得できなかった
- N12 Mark Harrower and Cynthia A. Brewer, "ColorBrewer.org: an online tool for selecting colour schemes for maps," *The Cartographic Journal* 40(1):27-37, 2003（Correll & Gleicher の参考文献一覧による）。ColorBrewer のサイトの画面の文言（S53）とコードのライセンス表示（S54）は取得済み。この論文と、Brewer の配色の選び方の解説は未取得
- N13 Borland と Taylor の "Rainbow Color Map (Still) Considered Harmful"（2007 年とされる）。書誌は記憶に基づき、取得した文献で確認できていない。URL を試したが別のサイトの表紙が返り、本文は未取得。虹色への批判は Crameri ほか（S46・S47）と matplotlib の資料（S49・S50）、Google（S51）で押さえた
- N14 Alberto Cairo, *How Charts Lie*（W. W. Norton, 2019。Correll らの参考文献一覧による）、*The Functional Art*（New Riders, 2012。Crameri らの参考文献一覧による）。*The Truthful Art* は取得した文献で確認していない。Datasaurus の標語は Autodesk のページ経由（S108）。書籍と本人のページは未取得
- N15 Anshul Vikram Pandey, Katharina Rall, Margaret L. Satterthwaite, Oded Nov, Enrico Bertini, "How Deceptive are Deceptive Visualizations?: An Empirical Analysis of Common Distortion Techniques," CHI 2015, ACM, 1469-1478（Correll らの参考文献一覧による）。Datawrapper の Docs が根拠として挙げる（S79 の出典ページが言及する）。論文は未取得
- N16 Kosara と Skau の "Judgment Error in Pie Chart Variations"（EuroVis 2016。書名は Semantic Scholar の記録による）。Kosara のブログは Drew Skau との研究と述べ、EuroVis の円グラフの論文に言及する。研究者本人のブログ（S43〜S45）で結論を確認。論文本体は未取得
- N17 Petra Isenberg, Anastasia Bezerianos, Pierre Dragicevic, Jean-Daniel Fekete（2011 年。15 人の実験。Datawrapper の記事の記述）。書名 "A Study on Dual-Scale Data Charts" と年は Semantic Scholar の記録による。誌名・巻号は未確認。HAL の URL は本文でなく入口のページを返した。論文本体は未取得で、結論の 1 文は Datawrapper 経由（S129。B）
- N18 "Decision making with visualizations: a cognitive framework across disciplines"（2018 年。書名・年は Semantic Scholar の記録による。URL のドメインは *Cognitive Research: Principles and Implications* のサイト）。URL は本文でなく入口のページを返した。未取得
- N19 William Playfair, *The Statistical Breviary*（1801）。Internet Archive の Google 走査の OCR テキストは取得したが、長い s が f と読まれた OCR で、逐語照合に向かないため引用しなかった。Atlas（1786 初版）は S110・S111 の 1787 年版の走査で代えた。棒グラフが Atlas の 1 枚（スコットランドの輸出入）であるという説は、取得した 1787 年版の目次に Scotland の輸出入の図がある程度の確認で、「最初の棒グラフ」という位置づけは二次資料の要約（検索結果）にとどまる
- N20 Florence Nightingale, *Notes on Matters Affecting the Health, Efficiency, and Hospital Administration of the British Army*（1858）。Wellcome 所蔵の複製として Lehigh の展示（S117）が出典を示す。原本は未取得。Science Museum の論文（S114・S115）経由
- N21 John Snow, *On the Mode of Communication of Cholera*（第 2 版。UCLA の Snow サイトが言及する）。UCLA の Snow サイト（S118・S119）が地図を示し解説する。原書は未取得。Brody H, Rip MR, Vinten-Johansen P, Paneth N, Rachman S, "Map-making and myth-making in Broad Street: the London cholera epidemic, 1854," *The Lancet* 356(9223), 64-68, 2000（UCLA の Snow サイトの出典欄による）の主張は、PubMed のページが Cookie 要求で取得できず、本文・抄録とも未取得
- N22 Charles Joseph Minard の 1869 年の図（École nationale des ponts et chaussées 所蔵とされる）。図の凡例は Wikipedia の英訳経由（S22）。ENPC のページは取得できなかった。年は Wikipedia の記載（1869-11-20）による
- N23 Michael Friendly, "A Brief History of Data Visualization"（2006）と Milestones Project。datavis.ca は接続できなかった。代わりに Friendly & Wainer（2021）の序章（著者の GitHub Pages 上の PDF。S112・S113）を使った

## W3C の文書の権利表示

本台帳が引用する W3C の文書の、URL・著作権表示・STATUS・ページがリンクするライセンスの記録である。2026-11-23 に各ページを取得して表記を写し、ページが指すライセンスの URL を開いて版を確かめた（各項目の取得日とは別）。本節は表記の記録であり、ライセンスの条件を満たすかの判断ではない。

| 番号 | 文書 | 著作権表示 | STATUS | ページがリンクするライセンス |
|---|---|---|---|---|
| S60 | [Understanding Success Criterion 1.4.1: Use of Color \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S61、S62 | [Understanding Success Criterion 1.4.11: Non-text Contrast \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S63 | [Understanding Success Criterion 1.4.3: Contrast (Minimum) \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |

※ ページの末尾は左のライセンスにリンクするが、[Permission to Use WAI Material](https://www.w3.org/WAI/about/using-wai-material/) は WAI のページに Document License が適用されると書く。どちらが効くかは確かめていないので、両方の全文を下に置く。

### ライセンスの全文

#### W3C Software and Document License（2023 版）

https://www.w3.org/copyright/software-license-2023/

```text
By obtaining and/or copying this work, you (the licensee) agree that you have read, understood, and will comply with the following terms and conditions.

Permission to copy, modify, and distribute this work, with or without modification, for any purpose and without fee or royalty is hereby granted, provided that you include the following on ALL copies of the work or portions thereof, including modifications:

The full text of this NOTICE in a location viewable to users of the redistributed or derivative work.

Any pre-existing intellectual property disclaimers, notices, or terms and conditions. If none exist, the W3C software and document short notice should be included.

Notice of any changes or modifications, through a copyright statement on the new code or document such as "This software or document includes material copied from or derived from [title and URI of the W3C document]. Copyright © [$year-of-document] World Wide Web Consortium. https://www.w3.org/copyright/software-license-2023/"

Disclaimers

THIS WORK IS PROVIDED "AS IS," AND COPYRIGHT HOLDERS MAKE NO REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO, WARRANTIES OF MERCHANTABILITY OR FITNESS FOR ANY PARTICULAR PURPOSE OR THAT THE USE OF THE SOFTWARE OR DOCUMENT WILL NOT INFRINGE ANY THIRD PARTY PATENTS, COPYRIGHTS, TRADEMARKS OR OTHER RIGHTS.

COPYRIGHT HOLDERS WILL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF ANY USE OF THE SOFTWARE OR DOCUMENT.

The name and trademarks of copyright holders may NOT be used in advertising or publicity pertaining to the work without specific, written prior permission. Title to copyright in this work will at all times remain with copyright holders.
```

#### W3C Document License（2023 版）

https://www.w3.org/copyright/document-license-2023/

```text
By using and/or copying this document, or the W3C document from which this statement is linked, you (the licensee) agree that you have read, understood, and will comply with the following terms and conditions:

Permission to copy, and distribute the contents of this document, or the W3C document from which this statement is linked, in any medium for any purpose and without fee or royalty is hereby granted, provided that you include the following on ALL copies of the document, or portions thereof, that you use:

A link or URL to the original W3C document.

The pre-existing copyright notice of the original author, or if it doesn't exist, a notice (hypertext is preferred, but a textual representation is permitted) of the form: "Copyright © [$date-of-document] World Wide Web Consortium. https://www.w3.org/copyright/document-license-2023/"

If it exists, the STATUS of the W3C document.

When space permits, inclusion of the full text of this NOTICE should be provided. We request that authorship attribution be provided in any software, documents, or other items or products that you create pursuant to the implementation of the contents of this document, or any portion thereof.

No right to create modifications or derivatives of W3C documents is granted pursuant to this license, except as follows: To facilitate implementation of the technical specifications set forth in this document, anyone may prepare and distribute derivative works and portions of this document in software, in supporting materials accompanying software, and in documentation of software, PROVIDED that all such works include the notice below. HOWEVER, the publication of derivative works of this document for use as a technical specification is expressly prohibited.

In addition, "Code Components" —Web IDL in sections clearly marked as Web IDL; and W3C-defined markup (HTML, CSS, etc.) and computer programming language code clearly marked as code examples— are licensed under the W3C Software License.

The notice is:

"Copyright © 2023 W3C®. This software or document includes material copied from or derived from [title and URI of the W3C document]."

Disclaimers

THIS DOCUMENT IS PROVIDED "AS IS," AND COPYRIGHT HOLDERS MAKE NO REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, NON-INFRINGEMENT, OR TITLE; THAT THE CONTENTS OF THE DOCUMENT ARE SUITABLE FOR ANY PURPOSE; NOR THAT THE IMPLEMENTATION OF SUCH CONTENTS WILL NOT INFRINGE ANY THIRD PARTY PATENTS, COPYRIGHTS, TRADEMARKS OR OTHER RIGHTS.

COPYRIGHT HOLDERS WILL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF ANY USE OF THE DOCUMENT OR THE PERFORMANCE OR IMPLEMENTATION OF THE CONTENTS THEREOF.

The name and trademarks of copyright holders may NOT be used in advertising or publicity pertaining to this document or its contents without specific, written prior permission. Title to copyright in this document will at all times remain with copyright holders.
```
