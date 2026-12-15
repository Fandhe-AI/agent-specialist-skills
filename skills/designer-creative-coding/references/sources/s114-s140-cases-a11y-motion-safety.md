# designer-creative-coding 出典台帳: 事例記事・動きの安全・代替表示（WCAG・WebKit・WHATWG・WebAIM）（S114〜S140）

[sources.md](../sources.md) から分けた台帳の一部。S114〜S140 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S114 Active Theory（Medium の事例記事）

> In some cases, such as on older mobile devices, performance didn’t allow for post processing. In order to ensure a smooth experience on all devices we use a timer during the render process and if it takes longer than the allotted amount of time to render we disable post processing entirely.
>
> Neve: WebGL and VR Active Theory Follow Jan 25, 2016

- 媒体・日付: Active Theory「Neve: WebGL and VR」2016-01-25（Wayback 2020-09-17 保存コピー）
- URL: https://web.archive.org/web/20200917060529/https://medium.com/active-theory/neve-webgl-and-vr-d42a25856d67
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: 描画に時間がかかる端末ではポストプロセスを自動で切る。性能の劣化を段階的に落とす設計の古典的な例

### S115 Active Theory

> Neve is a small 3D WebGL ThreeJS experiment developed over 4 days

- 媒体・日付: Active Theory「Neve: WebGL and VR」2016-01-25（Wayback 2020-09-17 保存コピー）
- URL: https://web.archive.org/web/20200917060529/https://medium.com/active-theory/neve-webgl-and-vr-d42a25856d67
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 4 日で作った実験。プロトタイプの規模の目安（制作会社の自己申告）

### S116 Active Theory

> A custom shader featuring simplex 3D noise allowed us to create a pattern that felt very organic in its movement.

- 媒体・日付: Active Theory「Neve: WebGL and VR」2016-01-25（Wayback 2020-09-17 保存コピー）
- URL: https://web.archive.org/web/20200917060529/https://medium.com/active-theory/neve-webgl-and-vr-d42a25856d67
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: ノイズのシェーダーで有機的な背景（星雲）を作る。手続き的な形状・色の作例

### S117 Active Theory

> our first priority is always to accomplish the client-facing task.

- 媒体・日付: Active Theory「The Story of Technology Built at Active Theory」2019-02-08（Wayback 2025-08-25 保存コピー）
- URL: https://web.archive.org/web/20250825001253/https://medium.com/active-theory/the-story-of-technology-built-at-active-theory-5d17ae0e3fb4
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 制作会社の進め方（まず依頼側の課題を終え、道具は必要に応じて自作する「top down」）

### S118 W3C（WCAG 2.2 Understanding）

> Web pages do not contain anything that flashes more than three times in any one second period, or the flash is below the general flash and red flash thresholds.
>
> Understanding SC 2.3.1 Three Flashes or Below Threshold (Level A)

- 媒体・日付: W3C「Understanding SC 2.3.1 Three Flashes or Below Threshold (Level A)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: 1 秒に 3 回を超える点滅を含めない（レベル A）。WebGL のシェーダー効果にも適用される

### S119 W3C（WCAG 2.2 Understanding）

> Motion animation triggered by interaction can be disabled, unless the animation is essential to the functionality or the information being conveyed.
>
> Understanding SC 2.3.3 Animation from Interactions (Level AAA)

- 媒体・日付: W3C「Understanding SC 2.3.3 Animation from Interactions (Level AAA)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/scroll-procedural-3d.md / references/design-history.md
- 備考: 操作で起きる動きを無効化できる（レベル AAA）。AAA は適合の必須ではないが、前庭障害のある人への配慮の基準になる

### S120 W3C（WCAG 2.2 Understanding）

> Another animation that is often non-essential is parallax scrolling.

- 媒体・日付: W3C「Understanding SC 2.3.3 Animation from Interactions (Level AAA)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md / references/design-history.md
- 備考: 視差スクロールは多くの場合本質的でない動き。前庭障害の例として挙がっている

### S121 W3C（WCAG 2.2 Understanding）

> For any moving, blinking or scrolling information that (1) starts automatically, (2) lasts more than five seconds, and (3) is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it
>
> Understanding SC 2.2.2 Pause, Stop, Hide (Level A)

- 媒体・日付: W3C「Understanding SC 2.2.2 Pause, Stop, Hide (Level A)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: 自動で始まり 5 秒を超える動きに、一時停止・停止・非表示の手段（レベル A）。背景の粒子・グラデーションの動きが該当しうる

### S122 MDN

> The prefers-reduced-motion CSS media feature is used to detect if a user has enabled a setting on their device to minimize the amount of non-essential motion.

- 媒体・日付: MDN「prefers-reduced-motion」
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: OS の「動きを減らす」設定を検出するメディア特性

### S123 MDN

> Animations such as scaling or panning large objects can be vestibular motion triggers.

- 媒体・日付: MDN「prefers-reduced-motion」
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md / references/design-history.md
- 備考: 大きな物体の拡大縮小・パンは前庭の引き金になりうる

### S124 web.dev（記事。著者名は取得したテキストで確認できない）

> so for these users reducing animations is a medical necessity

- 媒体・日付: web.dev「prefers-reduced-motion: Sometimes less movement is more」
- URL: https://web.dev/articles/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 動きの削減が一部の利用者にとって医学的に必要、という説明

### S125 web.dev（同記事）

> indicating that interfaces should minimize movement or animation, preferably to the point where all non-essential movement is removed.

- 媒体・日付: web.dev「prefers-reduced-motion: Sometimes less movement is more」
- URL: https://web.dev/articles/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: reduce は「動きを最小限に、できれば本質でない動きをすべて除く」要請

### S126 James Craig（WebKit ブログ）

> The feature can be used in a CSS @media block or through the window.matchMedia() interface in JavaScript.

- 媒体・日付: WebKit ブログ「Responsive Design for Motion」2017-05-15
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: CSS だけでなく window.matchMedia() で JavaScript からも読める（WebGL の描画を止める判定に使う）

### S127 James Craig（WebKit ブログ）

> Web designers and developers can use this feature to serve alternate animations that avoid motion sickness triggers experienced by some site visitors.

- 媒体・日付: WebKit ブログ「Responsive Design for Motion」2017-05-15
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: 設定に応じて代替の動きを出す、という使い方。動きを消すだけでなく置き換えもできる

### S128 Val Head（A List Apart）

> As animated interfaces increasingly become the norm, more people have begun to notice that large-scale motion on screen can cause them dizziness, nausea, headaches, or worse.

- 媒体・日付: A List Apart「Designing Safer Web Animation For Motion Sensitivity」2015-09-08
- URL: https://alistapart.com/article/designing-safer-web-animation-for-motion-sensitivity/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 画面上の大きな動きが、めまい・吐き気・頭痛を起こしうる

### S129 WHATWG（HTML Standard）

> When a canvas element represents embedded content, the user can still focus descendants of the canvas element (in the fallback content)

- 媒体・日付: html.spec.whatwg.org「The canvas element」
- URL: https://html.spec.whatwg.org/multipage/canvas.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: canvas の子孫要素（フォールバック内容）はフォーカスできる。canvas の外に操作と意味を DOM で持たせる根拠

### S130 WHATWG（HTML Standard）

> In non-visual media, and in visual media if scripting is disabled for the canvas element or if support for canvas elements has been disabled, the canvas element represents its fallback content instead.

- 媒体・日付: html.spec.whatwg.org「The canvas element」
- URL: https://html.spec.whatwg.org/multipage/canvas.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md
- 備考: 非視覚メディア・スクリプト無効のとき、canvas はフォールバック内容を表す

### S131 Lucas_Lamonier（three.js フォーラムのスレッド開始者。2025-09-19）

> if all the text is inside the three canvas screen readers will not be able to read it.

- 媒体・日付: discourse.threejs.org「Accessibility for 3D websites」
- URL: https://discourse.threejs.org/t/accessibility-for-3d-websites/87092.md
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: canvas の中に全文を置くと読み上げが読めない、という開発者の指摘。フォーラムの質問で、公式見解ではない

### S132 pmndrs（@react-three/a11y のドキュメント）

> @react-three/a11y brings accessibility to webGL with easy-to-use react-three-fiber components: Focus and focus indication Tab index and keyboard navigation Screen reader support and alt-text Roles and cursor shapes Descriptive links

- 媒体・日付: a11y.docs.pmnd.rs/introduction
- URL: https://a11y.docs.pmnd.rs/introduction
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: R3F 向けのアクセシビリティ補助ライブラリが提供する機能の一覧（ライブラリ自身の説明。実際の支援技術での効果は未検証）

### S133 Adrian Roselli

> When the industry awards and attaboys only go to the pretty sites, then performant, accessible, functional, slim sites are the first to go.

- 媒体・日付: adrianroselli.com「We Reward the Wrong Things」2016-06-20（2019-01-30 更新）。引用は本人のツイートの再掲
- URL: https://adrianroselli.com/2016/06/we-reward-the-wrong-things.html
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 賞が見た目だけを評価すると、軽く・アクセシブルなサイトが落ちるという批判。2016 年の記事で、WebGL 作品の評価に直接の言及はない

### S134 Adrian Roselli

> As an industry, in general we praise sites that look good, maybe with nifty animations, cool hover effects, and the mythical 60fps golden standard.

- 媒体・日付: adrianroselli.com「We Reward the Wrong Things」2016-06-20（2019-01-30 更新）。引用は本人のツイートの再掲
- URL: https://adrianroselli.com/2016/06/we-reward-the-wrong-things.html
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 「60fps」を理想とする風潮への批判

### S135 Awwwards（Developer Award の紹介）

> demonstrate what it means to be inclusive of all people, regardless of device or browser.

- 媒体・日付: awwwards.com/developer-award/
- URL: https://www.awwwards.com/developer-award/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: Awwwards は Developer Award の趣旨に「すべての人に開かれていること」を掲げる。個別の採点は次の項目

### S136 Awwwards（Lacoste Polo Factory の審査表）

> Semantics / SEO Animations / Transitions Accessibility WPO Responsive Design Markup / Meta-data 6.60 / 10 9.20 / 10 6.00 / 10 7.60 / 10 7.20 / 10 7.00 / 10

- 媒体・日付: awwwards.com/sites/lacoste-polo-factory（取得日の掲載値）
- URL: https://www.awwwards.com/sites/lacoste-polo-factory
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: Developer Award の項目別の平均（アニメーション 9.20、アクセシビリティ 6.00）。審査の採点表そのもの。値は掲載時点のもの

### S137 Awwwards

> Design: 40% points Usability: 30% points Creativity: 20% points Content: 10% points.

- 媒体・日付: awwwards.com/about-evaluation/
- URL: https://www.awwwards.com/about-evaluation/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: SOTD の配点（Design 40%・Usability 30%・Creativity 20%・Content 10%）。アクセシビリティは配点の項目にない（Developer Award 側の採点項目にある）

### S138 Zurb Radar（ニュース記事）

> The motion gets a 9. The thing that decides whether a screen reader user can use the page gets a 6.

- 媒体・日付: Zurb Radar 2026-07-25
- URL: https://radar.zurb.com/article/your-award-winning-site-might-be-locking-people-out
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 動きは 9、読み上げの可否に関わる点は 6、という記事の主張（Awwwards の採点表と整合）。記事は「選択の結果」と論じる

### S139 WebAIM

> 95.9% of home pages had detected WCAG 2 failures.
>
> The 2026 report on the accessibility of the top 1,000,000 home pages

- 媒体・日付: WebAIM「The WebAIM Million」2026 年版
- URL: https://webaim.org/projects/million/
- 取得日: 2026-11-16
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 上位 100 万のホームページで自動検出された WCAG 2 の失敗が 95.9%（2025 年は 94.8%）。WebGL 作品に限った数値ではない

### S140 Maciej Cegłowski

> I love sprawling Javascript experiments or well-designed web apps. This talk isn't about any of those. It's about mostly-text sites

- 媒体・日付: idlewords.com「The Website Obesity Crisis」2015-10-29 の講演の文字起こし
- URL: https://idlewords.com/talks/website_obesity.htm
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 重さへの批判の射程。大きな画像・動画・JavaScript の実験を好むと断ったうえで、文章中心のサイトの肥大化を批判している。WebGL 作品への批判として引用しない
