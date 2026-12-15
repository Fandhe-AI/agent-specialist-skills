# designer-creative-coding 出典台帳: シェーダーの学習・WebGL の周辺・追補（Quilez・Book of Shaders・メーリングリスト）（S141〜S167）

[sources.md](../sources.md) から分けた台帳の一部。S141〜S167 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S141 Inigo Quilez（自サイトの記事一覧）

> all technical code snippets you'll find are under the MIT license so you can easily reuse them, but the mathematical/shader art is protected and requires a license for use.

- 媒体・日付: iquilezles.org/articles/
- URL: https://iquilezles.org/articles/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: コード断片は MIT、「数学的・シェーダーアート」は保護され利用に許諾が要る、という著者の明示。式の流用は MIT の表示を守る

### S142 Inigo Quilez

> When doing procedural graphics it's always a good idea to add color variation to the elements of the image.

- 媒体・日付: iquilezles.org/articles/palettes/
- URL: https://iquilezles.org/articles/palettes/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: 手続き的な絵では色の変化を足すとよい、という指針。数式による配色はグラデーション背景に使える

### S143 Patricio Gonzalez Vivo（The Book of Shaders の LICENSE）

> I share this Work for educational purposes, and you can link to it, through an URL, proper attribution and unmodified screenshot, as part of your educational material.
>
> All rights reserved. I am the sole copyright owner of this Work. You cannot host, display, distribute or share this Work in any form, including physical and digital.

- 媒体・日付: github.com/patriciogonzalezvivo/thebookofshaders の LICENSE（2025 年表記）
- URL: https://github.com/patriciogonzalezvivo/thebookofshaders/blob/master/LICENSE
- 取得日: 2026-11-16
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: 照合は raw.githubusercontent.com/patriciogonzalezvivo/thebookofshaders/master/LICENSE の同ファイル。全権利留保。リンクと無改変のスクリーンショットだけが許される。本文は引用も翻訳もしない（章名と本 skill の分析だけを使う）

### S144 AIGA Eye on Design（記事の地の文）

> What started in 2001 as a side project has since become a worldwide environment used by thousands of people to explore the creative possibilities of coding

- 媒体・日付: AIGA Eye on Design「Processing: the Software that Shaped Creative Coding」
- URL: https://eyeondesign.aiga.org/processing-the-software-that-shaped-creative-coding/
- 取得日: 2026-11-15
- 検証区分: R
- 使用箇所: references/design-history.md
- 備考: Processing の開始年（2001）。記事の地の文で、共同創設者の発言ではない。2001 年は Wikipedia の First appeared 欄とも一致する

### S145 Wikipedia（Chrome Experiments の項）

> Launched on March 1, 2009, Google Chrome Experiments is an official Google website

- 媒体・日付: en.wikipedia.org/wiki/Chrome_Experiments
- URL: https://en.wikipedia.org/wiki/Chrome_Experiments
- 取得日: 2026-11-15
- 検証区分: R
- 使用箇所: references/design-history.md
- 備考: Wikipedia は開始日を 2009-03-01 とし、Google の告知記事の日付（2009-03-18）と食い違う。どちらも 2009 年。日付が要るときは告知記事の日付を使う

### S146 Khronos WebGL ワーキンググループ

> When WebGL 2.0 first shipped in 2017, it was a huge step forward in terms of graphics capabilities

- 媒体・日付: Khronos ブログ 2022-02-09（Wayback 保存コピー）
- URL: https://web.archive.org/web/20261014074649/https://www.khronos.org/blog/webgl-2-achieves-pervasive-support-from-all-major-web-browsers
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: WebGL 2.0 の初出荷は 2017 年（Khronos の記述）。全主要ブラウザの対応は 2022 年

### S147 three.js リポジトリ（package.json、タグ r187）

> "name": "three", "version": "0.187.0"

- 媒体・日付: github.com/mrdoob/three.js の r187 タグの package.json
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/package.json
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: タグ r187 の npm パッケージ版は 0.187.0。CDN の URL に書く版（three@0.187.0）の根拠

### S148 Wikipedia（Three.js の項）

> Stable release 187 [ 3 ] / 30 October 2026

- 媒体・日付: en.wikipedia.org/wiki/Three.js（取得 2026-11-15）
- URL: https://en.wikipedia.org/wiki/Three.js
- 取得日: 2026-11-15
- 検証区分: R
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: r187 の公開日（2026-10-30）。更新の頻度は出典を取っていない。実装時に最新の版を確認する

### S149 web.dev（S124・S125 と同じ記事）

> Note that the parentheses around the actual media query are obligatory

- 媒体・日付: web.dev「prefers-reduced-motion」
- URL: https://web.dev/articles/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: JavaScript で matchMedia に渡す文字列は括弧が必須。括弧が無いと常に false になる誤りが起きやすい

### S150 MDN

> This is especially useful for saving resources and improving performance by letting a page avoid performing unnecessary tasks when the document isn't visible.

- 媒体・日付: MDN「Page Visibility API」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/shader-gradient-background.md
- 備考: タブが見えないときに無駄な処理を避ける。描画ループの停止に使う

### S151 MDN

> The HTMLCanvasElement.getContext() method returns a drawing context on the canvas, or null if the context identifier is not supported, or the canvas has already been set to a different context mode.

- 媒体・日付: MDN「HTMLCanvasElement: getContext()」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/getContext
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: 文脈が得られないと null が返る。null のときに代替表示へ進む判定に使う

### S152 Processing 公式（Overview）

> On August 9th 2021, we celebrated the twentieth anniversary of the first Processing software release.

- 媒体・日付: processing.org/overview
- URL: https://processing.org/overview/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: Processing の最初のソフトウェア公開は 2001-08-09（20 周年を 2021-08-09 に祝った、との記述による）

### S153 James Craig（WebKit ブログ）

> It was added in iOS 7 to allow users the ability to disable parallax and app launching animations.

- 媒体・日付: WebKit ブログ「Responsive Design for Motion」2017-05-15
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: iOS 7 で「視差とアプリ起動の動き」を切る設定（Reduce Motion）が入った

### S154 James Craig（WebKit ブログ）

> The prefers-reduced-motion media feature was first proposed to the CSS Working Group in 2014

- 媒体・日付: WebKit ブログ「Responsive Design for Motion」2017-05-15
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: prefers-reduced-motion は 2014 年に CSS WG へ提案された。WebKit の対応は 2017 年の記事で告知

### S155 Casey Reas（同対談記事）

> If you were learning computer programming at that time you were doing classes in a computer science department. You were only working with text and math, and for visual people—people who are about the sensation of aesthetics—working in those classes, you would either stay for a few weeks and leave, or you would stay for a year and you’d be in pain.

- 媒体・日付: AIGA Eye on Design「Processing: the Software that Shaped Creative Coding」
- URL: https://eyeondesign.aiga.org/processing-the-software-that-shaped-creative-coding/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: 当時の入口の問題（計算機科学の授業はテキストと数学だけで、視覚の人は数週間で去るか、苦痛を抱えて残る）。Processing が解こうとした課題

### S156 Khronos WebGL ワーキンググループ

> One of the great headaches of developing interactive graphics applications for online deployment is covering every base. Your targets likely include a near-infinite combination of browser vendors, browser versions, and graphics hardware.

- 媒体・日付: Khronos ブログ 2022-02-09（Wayback 保存コピー）
- URL: https://web.archive.org/web/20261014074649/https://www.khronos.org/blog/webgl-2-achieves-pervasive-support-from-all-major-web-browsers
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: Khronos が述べる WebGL の存在理由（ブラウザ・版・GPU の組み合わせが膨大という配備の悩みを均す）

### S157 Khronos WebGL ワーキンググループ

> WebGL 2.0 delivers the OpenGL ES 3.0 feature set, adding access to key features including transform feedback, instanced rendering, multiple render targets, uniform buffer objects, occlusion queries

- 媒体・日付: Khronos ブログ「WebGL 2.0 Achieves Pervasive Support from all Major Web Browsers」2022-02-09（Wayback 2026-10-14 保存コピー）
- URL: https://web.archive.org/web/20261014074649/https://www.khronos.org/blog/webgl-2-achieves-pervasive-support-from-all-major-web-browsers
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: WebGL 2.0 の追加機能（トランスフォームフィードバック・インスタンス描画・複数レンダーターゲット・一様バッファ・オクルージョンクエリなど）

### S158 Khronos WebGL Wiki

> To recover from a lost context you must take the following steps 1) add a lost context handler and tell it to prevent the default behavior

- 媒体・日付: Khronos WebGL Public Wiki「HandlingContextLost」（Wayback 保存コピー）
- URL: https://web.archive.org/web/20250129140616/https://www.khronos.org/webgl/wiki/HandlingContextLost
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: context lost を復元可能にする第 1 段（ハンドラーで既定動作を止める）

### S159 Khronos WebGL Wiki

> re-setup all your WebGL state and re-create all your WebGL resources when the context is restored.

- 媒体・日付: Khronos WebGL Public Wiki「HandlingContextLost」（Wayback 2025-01-29 保存コピー。現行は wikis.khronos.org で、本環境では 403）
- URL: https://web.archive.org/web/20250129140616/https://www.khronos.org/webgl/wiki/HandlingContextLost
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: context restored の後に、状態と全 WebGL 資源を作り直す（以前の資源は無効になる）

### S160 MDN

> The Intersection Observer API provides a way to asynchronously observe changes in the intersection of a target element with an ancestor element or with a top-level document's viewport

- 媒体・日付: MDN「Intersection Observer API」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/shader-gradient-background.md
- 備考: 要素が画面内にあるかを非同期に観測する。画面外の canvas の描画を止める判定に使える

### S161 Jonathan Avila（W3C WAI-IG メーリングリストへの返信、2021-07-27）

- 要旨のみ: 投稿ページにライセンスへの直接のリンクが無く、利用条件が未確認のため、逐語の引用を置かない
- 要旨: 実務者の方法として、操作部の上に見えない HTML を重ねる方法と、ARIA のライブリージョンとキーボードハンドラーを使う方法が挙がる。本 skill 側の言葉であり、発言者の発言ではない
- 媒体・日付: w3.org の w3c-wai-ig アーカイブ「RE: WebGL experiences & accessibility」
- URL: https://lists.w3.org/Archives/Public/w3c-wai-ig/2021JulSep/0092.html
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md
- 備考: WebGL 体験の支援技術対応の実務の方法（操作部の上に見えない HTML を重ねる、または ARIA ライブリージョンとキーボードハンドラー）。メーリングリスト上の実務者の意見で、規格の定めではない。 ライセンス未確認（2026-11-23 に取得した次のページの HTML にライセンスへの直接のリンクが無い: https://lists.w3.org/Archives/Public/w3c-wai-ig/2021JulSep/0092.html）。

### S162 Jonathan Avila

- 要旨のみ: 投稿ページにライセンスへの直接のリンクが無く、利用条件が未確認のため、逐語の引用を置かない
- 要旨: ARIA のライブリージョンを使う方法には、音声認識や点字ディスプレイなどの支援技術にとって欠点がある、という指摘。本 skill 側の言葉であり、発言者の発言ではない
- 媒体・日付: w3.org の w3c-wai-ig アーカイブ「RE: WebGL experiences & accessibility」
- URL: https://lists.w3.org/Archives/Public/w3c-wai-ig/2021JulSep/0092.html
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md
- 備考: ARIA ライブリージョン方式は、音声認識や点字ディスプレイにとって欠点がある、という同氏の指摘（意見）。 ライセンス未確認（2026-11-23 に取得した次のページの HTML にライセンスへの直接のリンクが無い: https://lists.w3.org/Archives/Public/w3c-wai-ig/2021JulSep/0092.html）。

### S163 Iulia Brehuescu（同メーリングリストへの質問、2021-07-26）

- 要旨のみ: 投稿ページにライセンスへの直接のリンクが無く、利用条件が未確認のため、逐語の引用を置かない
- 要旨: 質問者が挙げた案の 1 つとして、別の単純な体験を用意する案がある。本 skill 側の言葉であり、発言者の発言ではない
- 媒体・日付: w3.org の w3c-wai-ig アーカイブ「RE: WebGL experiences & accessibility」
- URL: https://lists.w3.org/Archives/Public/w3c-wai-ig/2021JulSep/0092.html
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md
- 備考: 質問者が挙げた 2 案（別の単純な体験を提供する／設定画面で動きやフォントを切り替える）。回答の合意ではなく、実務者の問いの例。 ライセンス未確認（2026-11-23 に取得した次のページの HTML にライセンスへの直接のリンクが無い: https://lists.w3.org/Archives/Public/w3c-wai-ig/2021JulSep/0092.html）。

### S164 abeto

> We spent weeks modeling everything by hand

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: 環境のモデリングを手作業で数週間かけた（制作者の自己申告）。3D 素材の工程の例

### S165 Jakob Nielsen

> Flash tends to degrade websites for three reasons: it encourages design abuse, it breaks with the Web's fundamental interaction principles, and it distracts attention from the site's core value.

- 媒体・日付: NN/g「Flash: 99% Bad」2000-10-29
- URL: https://www.nngroup.com/articles/flash-99-percent-bad/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: Flash が使い勝手を損なう 3 つの理由（悪いデザインの誘発・Web の基本原則を破ること・サイトの核の価値から注意をそらすこと）

### S166 p5.js 公式（About）

> The Processing Ecosystem Processing Processing.py Processing for Android Processing for Pi p5.js

- 媒体・日付: p5js.org/about
- URL: https://p5js.org/about/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: p5.js 公式ページは、p5.js を Processing の仲間（The Processing Ecosystem）の一つとして並べる

### S167 p5.js 公式（About）

> Lauren Lee McCarthy p5.js Creator and Lead, 2013-2020

- 媒体・日付: p5js.org/about
- URL: https://p5js.org/about/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: p5.js の作者・リード（2013-2020）の記載。p5.js の公開日そのものではない
