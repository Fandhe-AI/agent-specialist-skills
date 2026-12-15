# designer-web 出典台帳: 色・基準・性能・追補（S71〜S87）

[sources.md](../sources.md) から分けた台帳の一部。S71〜S87 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S71 W3C「CSS Color Module Level 4」

> The hue angle in HSL is not perceptually uniform; colors appear bunched up in some areas and widely spaced in others.

- 媒体・日付: W3C（技術仕様）, 取得時点
- URL: https://www.w3.org/TR/css-color-4/
- 取得日: 2026-11-23
- 検証区分: A
- 備考: HSL の色相は知覚的に均等でない、と仕様自身が説明する箇所。OkLCh は明度が見た目の明度に対応する。配色を『明度・彩度・色相』で組む根拠（oklch は MDN の項、S72）。仕様は改訂されうる

### S72 MDN「oklch()」

> Here, 100% is equal to 0.4 for the C value.

- 媒体・日付: MDN Web Docs, 取得時点（ページの最終更新 2026-08-27）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/oklch
- 取得日: 2026-11-15
- 検証区分: A
- 備考: oklch() の構文（L・C・H）。C の 100% は 0.4 に当たる、という数値の定義。Oklab の円筒座標形式という位置づけ。配色の試作を『明度を揃えて色相を回す』形で行う実装上の根拠

### S73 Evil Martians「OKLCH in CSS: why we moved from RGB and HSL」

> Unlike hsl(), OKLCH is better for color modifications and palette generation. It uses perceptual lightness, so no more unexpected results, like we had with darken() in Sass.

- 媒体・日付: Evil Martians ブログ（Andrey Sitnik・Travis Turner）, 2025-09-17（ページの記載。MDN の oklch の項は同記事を『(2024)』と記す。年が食い違う）
- URL: https://evilmartians.com/chronicles/oklch-in-css-why-quit-rgb-hsl
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 制作会社が自社で RGB・HSL から OKLCH へ移った理由。知覚的な明度のため、パレット生成・加工の結果が予測しやすい、と述べる。制作会社の自己申告で、標準の仕様ではない。広色域（P3）の指定にも使える、と書く（同ページ）

### S74 W3C「Understanding SC 1.4.3: Contrast (Minimum)」

> The visual presentation of text and images of text has a contrast ratio of at least 4.5:1, except for the following: Large Text Large-scale text and images of large-scale text have a contrast ratio of at least 3:1

> Understanding SC 1.4.3 Contrast (Minimum) (Level AA)

> The 4.5:1 ratio is used in this success criterion to account for the loss in contrast that results from moderately low visual acuity, congenital or acquired color deficiencies, or the loss of contrast sensitivity that typically accompanies aging.

- 媒体・日付: W3C WAI（WCAG 2.2 の解説）, 取得時点
- URL: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- 取得日: 2026-11-15（3 つ目の引用の追記は 2026-11-16）
- 検証区分: A
- 備考: 文字のコントラスト比の基準（通常 4.5:1、大きい文字 3:1）。レベル AA。画像の上の文字・半透明の面での可読性の判断に使う。数値は WCAG の定義で、見た目の好みの問題ではない。追記行: 適合レベル（AA）の表記の逐語（2 つ目）と、4.5:1 の根拠に加齢によるコントラスト感度の低下が含まれるという「根拠の節」の逐語（3 つ目。同じ URL の別の節）。3 つ目は 2026-11-16 に同じ URL を新規に取得して照合した

### S75 W3C「Understanding SC 2.2.2: Pause, Stop, Hide」

> For any moving, blinking or scrolling information that (1) starts automatically, (2) lasts more than five seconds, and (3) is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it

> Understanding SC 2.2.2 Pause, Stop, Hide (Level A)

- 媒体・日付: W3C WAI, 取得時点
- URL: https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 自動で始まり 5 秒を超えて続く動く情報には、止める手段を用意する、という基準（レベル A）。背景動画・ループする演出の根拠。本文の言い回しは取得本文のとおり（1 文）。追記行: 適合レベル（A）の表記の逐語（2 つ目）

### S76 MDN「prefers-reduced-motion」

> reduce Indicates that a user has enabled the setting on their device for reduced motion.

- 媒体・日付: MDN Web Docs, 取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 利用者が OS で『動きを減らす』を選んだことを CSS で検出する仕組み。スクロール連動・視差・自動再生の演出の弱める分岐の根拠

### S77 web.dev「Largest Contentful Paint (LCP)」

> To provide a good user experience, sites should strive to have Largest Contentful Paint of 2.5 seconds or less.

> To ensure you're hitting this target for most of your users, a good threshold to measure is the 75th percentile of page loads, segmented across mobile and desktop devices.

- 媒体・日付: web.dev（Google）, 取得時点
- URL: https://web.dev/articles/lcp
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 大きな画像・見出しの表示の速さの目標（2.5 秒以下、75 パーセンタイル）。ヒーロー画像を大きく見せる構図の代償を測る基準。Google の推奨値で、利用者の体感の全てではない。追記行: 75 パーセンタイルの逐語（2 つ目）

### S78 MDN「Variable fonts guide」

> The five currently registered axes are weight, width, slant, italic, and optical size.

- 媒体・日付: MDN Web Docs, 取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Fonts/Variable_fonts
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 可変フォントの登録済みの軸（太さ・幅・傾斜・イタリック・オプティカルサイズ）。1 つのファイルで連続的に変えられる。書体の選択・文字組の規則は designer-typography の領分で、ここは『動きや強調に使える軸』の根拠にとどめる

### S79 MDN「backdrop-filter」

> backdrop-filter: blur(10px);

- 媒体・日付: MDN Web Docs, 取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 背景のぼかしを CSS で作る指定の例（半透明の面の背後をぼかす）。グラスモーフィズム・Liquid Glass 風の表現を Web で作る際の実装の入口。見た目の可読性は WCAG の基準（S74）で別に確かめる

### S80 WebAIM「The WebAIM Million（2026）」

> 95.9% of home pages had detected WCAG 2 failures.

> Low contrast text, below the WCAG 2 AA thresholds, was found on 83.9% of home pages, an increase from 79.1% in 2025.

- 媒体・日付: WebAIM, 2026-02 の調査（取得時点）
- URL: https://webaim.org/projects/million/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 上位 100 万サイトのホームページを自動検査した結果。自動検出できる失敗だけの数なので、実際の適合率はもっと低い（WebAIM 自身が『確実にそれ以下』と書く）。低コントラスト文字が最多（83.9%）。画像が増え続けている（1 ページ平均 66.6 枚）ことも同ページにある

### S81 WebAIM「The WebAIM Million（2026）」（ページの複雑さ・画像）

> The average number of page elements increased to 1437 per home page in February 2026

> a 14.3% increase in only one year

- 媒体・日付: WebAIM, 2026-02 の調査
- URL: https://webaim.org/projects/million/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ホームページの要素数が 1 ページ平均 1,437（前年比 14.3% 増）。見た目の凝り方が増す方向の数字で、重さ・複雑さの批判（S82）の裏づけにはなるが、『凝った見た目が原因』とは同ページは述べていない。追記行: 前年比の逐語（2 つ目。1 つ目の引用の続き）

### S82 Maciej Cegłowski「The Website Obesity Crisis」

> I love big websites packed with images. I love high-resolution video. I love sprawling Javascript experiments or well-designed web apps. This talk isn't about any of those.

- 媒体・日付: idlewords.com（Web Directions Sydney の講演の文章版）, 2015-10-29
- URL: https://idlewords.com/talks/website_obesity.htm
- 取得日: 2026-11-15
- 検証区分: C
- 備考: ページの重量の肥大への批判。『美しいサイトはどんな大きさでもあり得る』と断った上で、文章中心のサイトが年々重くなることを問題にする。画像を多用する表現を否定する講演ではない。2015 年の数値（平均 2MB 近く）は古く、現在の値としては使わない

### S83 abeto（制作スタジオ）「Igloo Inc: Case Study」（previs と性能の計測）

> For sections that are difficult to communicate with static mocks alone, we create simple “previs” animations. These are quick, untextured renders designed to clarify our ideas and get everyone on the same page before we dive into execution.

> Another advantage of working directly in the browser is that we can continuously measure performance during development, making adjustments as needed to ensure smooth navigation on low-end devices.

- 媒体・日付: Awwwards（事例記事）, 2024-10-31
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 静止画で伝わりにくい動きは、質感なしの簡易アニメ（previs）で合意を取り、その後はブラウザ上でコードと 3D を同時に作り、開発中から性能（低スペック端末でも滑らかか）を測る、という分担と順序。方向性の合意を『動きの見本』で取る実例。スタジオの自己申告

### S84 Bruno Simon「Bruno’s Portfolio Case Study」（性能の制約）

> Most of the time, performance is the real constraint on creativity.

> It’s even more challenging on the web than in native games, because users expect instant access to information, and it has to run smoothly on their device no matter how powerful it is.

- 媒体・日付: Awwwards（本人の事例記事）, 2026-03-11
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 没入型サイトの作者自身が、表現の制約は性能だと述べる。草を少数の葉でループさせるなど『全面を覆うように見せる工夫』で GPU メモリを抑える、という実装の記述がある。本 skill は技法を深追いしないが、『見せ方の工夫は性能の制約から生まれる』という事実の根拠として使う

### S85 Hacker News（Algolia API の検索結果）「Liquid Glass」関連の投稿

> Liquid Glass Is Cracked, and Usability Suffers in iOS 26

- 媒体・日付: Hacker News, 投稿 2025-10-10（取得 2026-11-15 時点の点数）。時点情報
- URL: https://hn.algolia.com/api/v1/search?query=liquid%20glass&tags=story&hitsPerPage=5
- 取得日: 2026-11-15
- 検証区分: R
- 備考: NN/g の批判記事（S45）を話題にした HN の投稿。取得時点で 752 点・コメント 526（API の値）。HN は技術者に偏る集団で、一般の利用者の反応ではない。点数・コメント数は日々変わる時点情報で、照合の対象は題名のみ。同じ検索で Web 上の屈折の再現（kube.io、495 点）も出る

### S86 Figma「Top Web design trends for 2026」（State of the Designer 2026 の引用）

> According to Figma's State of the Designer 2026 report, 72% of designers now use generative AI in their workflows—and 91% say it improves the quality of their outputs, not just their speed.

- 媒体・日付: Figma リソースライブラリ, 2026 年版（調査本体は取得していない）
- URL: https://www.figma.com/resource-library/web-design-trends/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Figma 自身の調査（906 人、5 地域）の数字を、同社の記事が引いたもの。ツール提供会社が自社の調査を自社の記事で使っており、『品質が上がると答えた』は自己申告。調査本体は取得しておらず、この数字を一般の実態としては使わない

### S87 Awwwards「Lando Norris」の作品ページ（2025 年の Site of the Day）

> Site of the Day - Nov 17, 2025 Lando Norris OFF+BRAND.

> This website uses a color palette of 2 colors

- 媒体・日付: Awwwards（作品ページ）, 2025-11-17 の SOTD
- URL: https://www.awwwards.com/sites/lando-norris
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Awwwards の作品ページの記載。SOTD は 2025-11-17、掲載された色は 2 色（蛍光の黄緑と黒に近い色）、タグは WebGL・GSAP・Webflow など。タグは応募者の自己申告で、『タグが無い＝使っていない』ではない。年間賞（Site of the Year）の受賞や得票は取得しておらず未検証（[unverified-and-limits.md](unverified-and-limits.md) の一覧）。『色数が少ない作品が評価される』という一般化の根拠にはならない（作品 1 件）
