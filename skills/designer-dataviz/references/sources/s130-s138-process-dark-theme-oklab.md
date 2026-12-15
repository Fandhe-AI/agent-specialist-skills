# designer-dataviz 出典台帳: 2026-11-16 の追補（進め方の出典・ダーク配色・配色の切り替え・色の計算）（S130〜S138）

[sources.md](../sources.md) から分けた台帳の一部。S130〜S138 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S130 GOV.UK（Service Manual）

> Before you start your research, you’ll need to interrogate that solution and reframe it as a problem to be solved.

- 媒体・日付: How the discovery phase works（Service Manual、2016-08-04 公開・2021-06-21 更新）
- URL: https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「解決策を渡されたら問題に戻す」。依頼（「棒グラフにして」など）の受け方・問いの立て方の根拠

### S131 Sarah Gibbons（Nielsen Norman Group）

> It is nearly impossible to improve a design without feedback from others. Their input helps you avoid mistakes and thus create higher quality work.

- 媒体・日付: Design Critiques: Encourage a Positive Culture to Improve Products（NN/g の記事、2016-10-23）
- URL: https://www.nngroup.com/articles/design-critiques/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 批評の目的についての NN/g の主張（調査機関の自称）。作った本人と別の目で見直す、という進め方の根拠

### S132 Sarah Gibbons（Nielsen Norman Group）

> Be a master chef, not a line cook: take the recipe as a framework, then tweak as needed. Each phase is meant to be iterative and cyclical rather than strictly linear.

- 媒体・日付: Design Thinking 101（NN/g の記事、2016-07-31 公開・2026-07-15 最終確認）
- URL: https://www.nngroup.com/articles/design-thinking/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 枠組みを「レシピ」ではなく出発点として使う。各段階が往復する点。調査機関の自称。取得ページの HTML は "i<strong>terative and cyclical</strong>" と語の途中に強調のタグを持つ。タグを除いた本文で照合した

### S133 Sam Goree・Bardia Doosti・David Crandall・Norman Su「Investigating the Homogenization of Web Design: A Mixed-Methods Approach」（プロジェクトページ）

> we show that designs have become significantly more similar since 2007, especially for page layouts where the average distance between sites decreased by over 30%.

> Synthesizing interviews from 11 experienced web design professionals with our computational analyses, we discuss causes of this homogenization including overlap in source code and libraries, color scheme standardization, and support for mobile devices.

- 媒体・日付: CHI ’21 の研究の公式プロジェクトページ（cv-web-history.neocities.org）, 2021（ページの日付は未確認）
- URL: https://cv-web-history.neocities.org/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Web のデザインの均質化を、2003〜2019 年の代表的サイトの画像で測り（レイアウトの距離が 30% 超縮小）、デザイナー 11 名のインタビューで原因（共有コード・ライブラリ、配色の標準化、モバイル対応）を論じた研究の、著者自身の要約。PDF 本体は取得できず（旧 URL は移転）、取得したのは著者のプロジェクトページの要約（原論文未取得）。サンプルは英語圏の企業・Webby 候補サイトに偏る（同ページ）。対象は Web のページの見た目で、図表の既定の見た目には直接当てはまらない（図表で同じことが起きるかは本 skill では未確認）

### S134 MDN「prefers-color-scheme」

> The prefers-color-scheme CSS media feature is used to detect if a user has requested light or dark color themes. A user indicates their preference through an operating system setting (e.g., light or dark mode) or a user agent setting.
>
> It’s been available across browsers since January 2020.

- 媒体・日付: MDN Web Docs, 取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 利用者が求めた配色（ライト／ダーク）を、メディア特性で検出できる、という定義の根拠。2 つ目の段落は、ブラウザーの対応状況（Baseline）の表示で、取得時点の情報。本 skill は版ごとの対応表を照合していない（未照合）

### S135 MDN「color-scheme」

> The color-scheme CSS property allows an element to indicate which color schemes it can comfortably be rendered in.
>
> User agents change the following aspects of the UI chrome to match the used color scheme: The color of the canvas surface. The default colors of scrollbars and other interaction UI.
>
> It’s been available across browsers since January 2022.

- 媒体・日付: MDN Web Docs, 取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 要素が描ける配色を宣言し、ブラウザーが、キャンバスの色・スクロールバーなどの既定の色を合わせる、という定義の根拠。2 つ目は UI の既定色の対象、3 つ目の段落は対応状況（Baseline）の表示で、取得時点の情報。本 skill は版ごとの対応表を照合していない（未照合）

### S136 Raluca Budiu（Nielsen Norman Group）

> I must say upfront that NN/g has not done its own research on dark mode.

> the smaller the font, the better it is for users to see the text in light mode.

> In other words, in users with normal vision, light mode leads to better performance most of the time.

> at this point we don’t recommend switching to dark mode by default if your target audience includes the general population. That being said, we strongly recommend that designers allow users to switch to dark mode if they want to

- 媒体・日付: Dark Mode vs. Light Mode: Which Is Better?（NN/g の記事、2020-02-02）
- URL: https://www.nngroup.com/articles/dark-mode/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 学術論文の文献整理で、NN/g 自身の調査ではない（1 つ目の段落）。文章を読む課題（視力・校正・短い語の判断）の研究が中心で、図やグラフの中の文字を測ったものではない。2 つ目は、校正の課題でフォントが小さいほどライトの利点が増えた、という研究（Piepenbrock ほか）の紹介。引用した研究の原論文は未取得。2020 年の記述で、その後の研究は反映していない

### S137 Gustavo M. Machado・Manuel M. Oliveira・Leandro A. F. Fernandes（色覚の違いのシミュレーションの公開ページ）

> According to this model the simulation of the perception of indivuduals with CVD is given by a single matrix multiplication

> Table 1 contains a set of pre-computed matrices for severities in the range [0.0,1.0] where 1.0 represents the highest severity or a case of dichromacy, and 0.0 represents absence of CVD.

> 1.0 0.152286 1.052583 -0.204868 0.114503 0.786281 0.099216 -0.003882 -0.048116 1.051998 0.367322 0.860646 -0.227968 0.280085 0.672501 0.047413 -0.011820 0.042940 0.968881

- 媒体・日付: 著者（UFRGS）の公開ページ「A Physiologically-based Model for Simulation of Color Vision Deficiency」。論文は IEEE Transactions on Visualization and Computer Graphics, Volume 15 (2009), Number 6, pp. 1291-1298（ページの記載。ページ自体の日付は未確認）
- URL: https://www.inf.ufrgs.br/~oliveira/pubs_files/CVD_Simulation/CVD_Simulation.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 3 つ目の引用は、ページの Table 1（シミュレーション用の行列）の重度 1.0（二色型）の行を、1 行に並べ直したもの。左から Protanomaly の 9 数（`0.152286` から `1.051998`）、Deuteranomaly の 9 数（`0.367322` から `0.968881`）の順で、Tritanomaly の 9 数は省いた。"indivuduals" は原文の綴り。取得したページは、この行列を掛ける RGB の種類（ガンマ付きか線形か）を述べていない（未確認）。論文本体（IEEE）は未取得。ページが述べるのは行列による色覚の違いの再現であり、特定の図の判読しやすさを検証したものではない

### S138 Björn Ottosson（Oklab の開発者の解説）

> Oklab is able to predict perceived lightness, chroma and hue well, while being simple and well-behaved numerically and easy to adopt.

> Oklab uses a D65 whitepoint, since this is what sRGB and other common color spaces use.

> `float l = 0.4122214708f * c . r + 0.5363325363f * c . g + 0.0514459929f * c . b ;`

> `float m = 0.2119034982f * c . r + 0.6806995451f * c . g + 0.1073969566f * c . b ;`

> `float s = 0.0883024619f * c . r + 0.2817188376f * c . g + 0.6299787005f * c . b ;`

> `0.2104542553f * l_ + 0.7936177850f * m_ - 0.0040720468f * s_`

> `1.9779984951f * l_ - 2.4285922050f * m_ + 0.4505937099f * s_`

> `0.0259040371f * l_ + 0.7827717662f * m_ - 0.8086757660f * s_`

> To test a color space it is not possible to simply check the distance in predictions in the tested color space however, since that will depend on the scaling of the color space.

- 媒体・日付: bottosson.github.io「A perceptual color space for image processing」、2020-12-23（ページの "Published" の記載）
- URL: https://bottosson.github.io/posts/oklab/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 3〜8 番目の引用は、同ページの `linear_srgb_to_oklab` の係数（線形 sRGB から LMS、立方根の後に L・a・b）。コード中の `c . r` の空白は、取得ページからタグを除いた結果の表記で、元の表示とは異なる。最後の引用は、色空間の中の距離は、その色空間の尺度に依存するため、そのままでは検証に使えないという記述で、Oklab 内のユークリッド距離を色差とみなしてよい根拠にはならない（ページは CIEDE2000 で評価した）。したがって Oklab 内の距離は、本 skill では「目安」で、しきい値を持たない
