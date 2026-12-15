# designer-material 出典台帳: Material の歴史（S01〜S13）

[sources.md](../sources.md) から分けた台帳の一部。S01〜S13 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

## 引用の台帳

### S01 Google design guidelines（Material design 初版）「Material is the metaphor」

> A material metaphor is the unifying theory of a rationalized space and a system of motion. The material is grounded in tactile reality, inspired by the study of paper and ink, yet technologically advanced and open to imagination and magic.

- 媒体・日付: 2014 年 6 月発表の仕様。本文は Wayback の 2015-01-01 の保存コピー
- URL: https://web.archive.org/web/20150101005702/http://www.google.com/design/spec/material-design/introduction.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Material の原則の 1 つ目。「紙とインクの研究に着想を得た、触覚的な現実に根ざした素材」という比喩の公式文言。発表日（2014 年 Google I/O）そのものの一次記録ではなく、保存コピーの日付で記録した。比喩の説明・Material の歴史に使える。

### S02 Google design guidelines（Material design 初版）「Goals」

> We challenged ourselves to create a visual language for our users that synthesizes the classic principles of good design with the innovation and possibility of technology and science. This is material design.

> Develop a single underlying system that allows for a unified experience across platforms and device sizes.

- 媒体・日付: Wayback 2015-01-01 の保存コピー
- URL: https://web.archive.org/web/20150101005702/http://www.google.com/design/spec/material-design/introduction.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 目標は「古典的なデザイン原則と技術の革新を総合した視覚言語」と「プラットフォームと画面サイズをまたぐ単一の体系」。デザインシステム論としては「単一の基盤を複数媒体で使う」宣言。

### S03 Google design guidelines（Material design 初版）「Bold, graphic, intentional」「Motion provides meaning」

> These elements do far more than please the eye. They create hierarchy, meaning, and focus.

> Motion respects and reinforces the user as the prime mover.

- 媒体・日付: Wayback 2015-01-01 の保存コピー
- URL: https://web.archive.org/web/20150101005702/http://www.google.com/design/spec/material-design/introduction.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 印刷由来の要素（タイポグラフィ・グリッド・余白・色）が階層と焦点をつくるという原則と、モーションを意味の担い手とする原則。同じ節は 2017-01-10 の保存コピー（material.io/guidelines）にもあるが、原文のダッシュの種類が異なる（2015 の保存コピーはエムダッシュ、2017 は短い横線）。

### S04 Google design guidelines（Material properties）

> Material has varying x & y dimensions (measured in dp) and a uniform thickness (1dp).

> Shadows result naturally from the relative elevation (z-position) between material elements.

- 媒体・日付: Wayback 2015-12-20 の保存コピー
- URL: https://web.archive.org/web/20151220063451/http://www.google.com/design/spec/what-is-material/material-properties.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 素材の物理規則（厚さは常に 1dp、影は相対的な高さ＝z 位置から生じる）。数値 1dp は本ページの原文で確認した出典あり。Material 初版（M2 以前）の規則であり、現行の M3 の表現とは異なりうる。

### S05 Google design guidelines（Elevation & shadows、初版の高さの表）

> Floating action button (FAB) Resting state: 6dp Pressed state: 12dp Card Resting state: 2dp Raised state: 8dp

> Dialogs 24dp Nav Drawer & Right drawer 16dp Modal bottom sheet 16dp

- 媒体・日付: Wayback 2016-01-03 の保存コピー
- URL: https://web.archive.org/web/20160103081051/https://www.google.com/design/spec/what-is-material/elevation-shadows.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 初版の部品別の高さ（FAB は静止 6dp・押下 12dp、カード静止 2dp・上げた状態 8dp、ダイアログ 24dp など）。歴史的な値で、現行 M3 の elevation と同じかは確認していない（M3 の elevation の数値は未取得）。数値の出典として引くときは「初版」と明記する。

### S06 Google design guidelines（Authentic motion）

> Avoid linear motion.

> Abrupt changes in speed or direction are jarring and draw attention.

- 媒体・日付: Wayback 2016-01-05 の保存コピー
- URL: https://web.archive.org/web/20160105074327/http://www.google.com/design/spec/animation/authentic-motion.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 線形の動きを避け、緩急をつける原則。具体的な ms の値はこのページの引用範囲には無い。

### S07 Google design guidelines（Metrics & keylines、初版のグリッド）

> All components align to an 8dp square baseline grid for mobile, tablet, and desktop.

> Screen edge left and right margins: 16dp Content associated with an icon or avatar left margin: 72dp Horizontal margins on mobile: 16dp. Vertical spacing Status bar: 24dp Toolbar: 56dp

- 媒体・日付: Wayback 2016-01-05 の保存コピー
- URL: https://web.archive.org/web/20160105074845/http://www.google.com/design/spec/layout/metrics-keylines.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 8dp ベースライングリッド、画面端の余白 16dp、ステータスバー 24dp、ツールバー 56dp（初版の値）。現行 M3 のレイアウト値と同一とは限らない。

### S08 Android Developers「Material Design」ページ

> Material design is a comprehensive guide for visual, motion, and interaction design across platforms and devices.

> Android now includes support for material design apps. To use material design in your Android apps, follow the guidelines defined in the material design specification and use the new components and functionality available in Android 5.0 (API level 21) and above.

- 媒体・日付: Wayback 2015-01-11 の保存コピー（Android 5.0 の時期）
- URL: https://web.archive.org/web/20150111050307/http://developer.android.com/design/material/index.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Material が Android 5.0（API 21）のテーマ・ウィジェット・影/アニメーション API として実装された記述。Material の公式な位置づけ（「視覚・モーション・インタラクションの包括的ガイド」）。

### S09 Zach Gibson（Google Design「When Material Made Its Global Debut」）

> I joined what was called the Art Department — a six-person team, supporting about 200 products across a company of over 35,000 people.

> At the time, design systems weren't really a thing, so Kennedy was a big deal — it had a clear typographic hierarchy and consistency in buttons and iconography, and it introduced white space across products — but it only focused on top-tier Google web products.

> The concept of Material Design focused on a material we’ve been familiar with for thousands of years: paper.

> At the time, I/O was an engineering conference that focused on product launches and code labs. They didn’t talk about design.

> Within a year, over a million products in the Android store used parts of the Material Design system

> When I started at Google in 2012, I joined what was called the Art Department


- 媒体・日付: 2024 年頃（Material 10 周年の企画。ページに日付表示なし）
- URL: https://design.google/library/material-design-launch-2014
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Google のデザイナー（Zach Gibson）による回想。紙をモデルにした経緯、2014 年の Google I/O が当時エンジニア向けの会議でデザインを語らなかったこと、発表から 1 年で 100 万を超える製品が採用したという主張。回想であり当事者の主観を含む。「100 万」は本人の記述で、独立の集計ではない。2012 年に入社した時点（6 番目の引用）の回想として、「デザインシステムはまだ一般的でなかった」とも述べ、Kennedy と呼ばれる刷新が上位の Web 製品に限られていた（本人の回想）。ページには画像のキャプション「Matías Duarte speaking about Material Design in 2014.」もある（キャプションは Gibson の文章ではなく、Duarte の発言の引用でもない。引用ブロックには載せない）。

### S10 Material Design（Material Theming 概要）

> Material Theming is the ability to systematically customize Material Design to better reflect your product’s brand.

- 媒体・日付: 本文は Wayback の 2019-11-18 の保存コピー（発表の時期は S12 の記事日付 2018-05-11 を参照）
- URL: https://web.archive.org/web/20191118143938/https://material.io/design/material-theming/overview.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ブランドに合わせて Material を体系的にカスタマイズする枠組み。画一化への公式の応答（S11 の記述と併せて読む）。

### S11 Engadget, Florence Ion（Material Theming の解説）

> The guidelines that the company originally wrote for Material Design encouraged developers to make apps that looked too much alike.

- 媒体・日付: 2018-05-12
- URL: https://www.engadget.com/2018-05-12-googles-material-theming-will-change-android.html
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 記者の地の文（Google が I/O 2018 で Material Theming を作った理由を説明した、という記者の要約）。Google 自身の発言ではない。「初版の指針が似たアプリを量産した」という Google 側の認識を伝える伝聞として扱い、Google の言葉として引用しない。

### S12 Matias Duarte（9to5Google の I/O 2018 取材記事内の発言）

> we have a design system for making design systems, so that anybody, no matter how small a developer they are or how few designers they have, can make a design system themselves using Material as the foundation for that,

> But we realized the most important thing about this release was the separation of style from function. So that ability of allowing developers and designers and craters to make it theirs by theming it, was the thing we wanted to highlight.

> So the idea of arbitrarily putting a stick in the ground at this I/O and saying that it’s “2” didn’t make much sense.

- 媒体・日付: 2018-05-11
- URL: https://9to5google.com/2018/05/11/google-material-design-theming-i-o-roundup/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 記者署名記事が書き起こした口頭発言（報道陣向けの取材での発言）。「デザインシステムをつくるためのデザインシステム」「スタイルと機能の分離」という Material Theming の位置づけと、I/O 2018 の発表を「2」と呼ばなかった理由。報道が「Material Design 2」と呼んだ（同記事）のは公式の名称ではない。書き起こしの精度は記者に依存する。

### S13 Material Design（Dark theme、M2 時代）

> Dark themes reduce the luminance emitted by device screens, while still meeting minimum color contrast ratios.

> The recommended dark theme surface color is #121212.

- 媒体・日付: Wayback 2019-12-26 の保存コピー
- URL: https://web.archive.org/web/20191226073755/https://material.io/design/color/dark-theme.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: M2 時代のダークテーマ指針（推奨の表面色 #121212）。M3 の baseline のダークの colorSurface は neutral6 と指定されている（S18。6 を tone と読むのは本 skill の読み）。具体の 16 進値は palette から決まり、本台帳では未取得。#121212 を M3 の既定値として扱わない。
