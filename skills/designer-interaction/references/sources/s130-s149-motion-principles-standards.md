# designer-interaction 出典台帳: 動きの原則・デザイン史・Web 標準の追補（S130〜S149）

[sources.md](../sources.md) から分けた台帳の一部。S130〜S149 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S130 John Lasseter

> the speed of an action defines how well the idea behind the action will read to an audience.

- 媒体・日付: John Lasseter「Principles of Traditional Animation Applied to 3D Computer Animation」Computer Graphics 21(4)、SIGGRAPH '87、1987-07（UCI の授業サイトの走査 PDF）
- URL: https://www.ics.uci.edu/~fowlkes/class/ics162/exercises/lasseter.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 「速さ」が動きに意味を与える、という 1987 年の主張（Timing の節）。引用は節の見出し直後の文。OCR の走査で、見出しの綴りに崩れがある

### S131 John Lasseter

> This paper describes the basic principles of traditional 2D hand drawn animation and their application to 3D computer animation.

- 媒体・日付: John Lasseter「Principles of Traditional Animation Applied to 3D Computer Animation」Computer Graphics 21(4)、SIGGRAPH '87、1987-07（UCI の授業サイトの走査 PDF）
- URL: https://www.ics.uci.edu/~fowlkes/class/ics162/exercises/lasseter.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 論文の要旨。伝統的な作画アニメの原則を 3D に適用する、という位置づけ（UI への転用は書いていない）

### S132 Bay-Wei Chang・David Ungar

> User interfaces are often based on static presentations, a model ill suited for conveying change. Consequently, events on the screen frequently startle and confuse users.

- 媒体・日付: Chang & Ungar「Animation: From Cartoons to the User Interface」UIST '93（Atlanta, 1993-11-03〜05, pp. 45-55）
- URL: https://bibliography.selflanguage.org/_static/animation.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: UI は静的な表示を前提とし、変化の伝達に向かず、利用者を驚かせ混乱させる、という 1993 年の問題設定

### S133 Bay-Wei Chang・David Ungar

> The principles of animation mentioned in this section are drawn from the excellent treatise on cartoon animation, Disney Animation: The Illusion of Life, by Disney animators Frank Thomas and Ollie Johnston
> The Self user interface has served as a testbed for the application of cartoon animation techniques as a means of making the interface easier to understand and more pleasant to use.

- 媒体・日付: Chang & Ungar「Animation: From Cartoons to the User Interface」UIST '93（Atlanta, 1993-11-03〜05, pp. 45-55）
- URL: https://bibliography.selflanguage.org/_static/animation.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: UI への転用は、Thomas & Johnston の『Disney Animation: The Illusion of Life』の原則を元にした、と著者自身が書く。Self という研究用 UI での試みで、製品の標準ではない

### S134 Bay-Wei Chang・David Ungar

> Anticipating motion with a small contrary motion and pacing the middle of transitions faster than the endpoints results in smoother and clearer movements.

- 媒体・日付: Chang & Ungar「Animation: From Cartoons to the User Interface」UIST '93（Atlanta, 1993-11-03〜05, pp. 45-55）
- URL: https://bibliography.selflanguage.org/_static/animation.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 小さな逆向きの動き（予備動作）と、遷移の中間を速く端を遅く、という技法の主張

### S135 Adobe

> Specifically, we will stop updating and distributing the Flash Player at the end of 2020

- 媒体・日付: Adobe Blog「Flash & the Future of Interactive Content」2017-07-25
- URL: https://blog.adobe.com/en/publish/2017/07/25/adobe-flash-update
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Flash Player の更新・配布を 2020 年末で止める、という Adobe 自身の発表。Apple・Facebook・Google・Microsoft・Mozilla との調整に触れる同記事の文脈は別の文

### S136 Steve Jobs（Apple）

> HTML5, the new web standard that has been adopted by Apple, Google and many others, lets web developers create advanced graphics, typography, animations and transitions without relying on third party browser plug-ins (like Flash).

- 媒体・日付: Apple「Thoughts on Flash」（署名 Steve Jobs・ページ末の日付 April, 2010。Wayback の 2011-01-01 の保存コピーで照合）
- URL: https://www.apple.com/hotnews/thoughts-on-flash/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Apple が Flash を許さない理由を述べた文書の中で、動きと遷移は HTML5・CSS・JavaScript で実現する、とする箇所。Apple 側の公式な立場

### S137 Jakob Nielsen

> About 99% of the time, the presence of Flash on a website constitutes a usability disease.

- 媒体・日付: Nielsen Norman Group「Flash: 99% Bad」2000-10-29
- URL: https://www.nngroup.com/articles/flash-99-percent-bad/
- 取得日: 2026-11-15
- 検証区分: C
- 備考: Flash を全面的に批判した 2000 年の論評。「99 %」は統計ではなく強調。Flash 全体への評価で、動きの設計一般の評価ではない

### S138 Sara Paul（NN/g）

> In our usability testing, we observed that websites with scrolljacking exhibit significant threats to user control and freedom, discoverability, attention, efficiency, and task success.

- 媒体・日付: Nielsen Norman Group「Scrolljacking 101」2023-08-06
- URL: https://www.nngroup.com/articles/scrolljacking-101/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: スクロールジャックは制御・発見性・注意・効率・課題の成功を脅かす、という NN/G の調査の観察

### S139 Sara Paul（NN/g）

> BBC’s use of scrolljacking was very successful in our testing because it helped participants comprehend the information and visualize the disaster.
> the scrolljack serves the functional purpose of adding supporting information through progressive disclosure.

- 媒体・日付: Nielsen Norman Group「Scrolljacking 101」2023-08-06
- URL: https://www.nngroup.com/articles/scrolljacking-101/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 同じ記事が、機能的な目的（段階的開示）があれば有効だった例を挙げる。批判一辺倒でなく両面を述べている

### S140 Val Head

> Even Apple discovered this the hard way when the animated transitions in iOS 7 started making some people sick.

- 媒体・日付: A List Apart「Designing Safer Web Animation For Motion Sensitivity」2015-09-08（Val Head。ページに 2020-04-30 の表記も併記）
- URL: https://alistapart.com/article/designing-safer-web-animation-for-motion-sensitivity/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: iOS 7 の遷移で気分が悪くなる人が出た、という記事の記述（iOS 7 の事象の一次の報告ではなく、筆者の説明）

### S141 W3C（Media Queries Level 5）

> The prefers-reduced-motion media feature is used to detect if the user has requested the system minimize the amount of non-essential motion it uses.

- 媒体・日付: W3C「Media Queries Level 5」Working Draft 2026-02-19（取得時点の版）
- URL: https://www.w3.org/TR/mediaqueries-5/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: prefers-reduced-motion の規格上の定義。規格は Working Draft の段階（版の状態は取得時点の記載）で、MDN は全ブラウザーの対応を 2020 年 1 月からとする（S77）

### S142 W3C（CSS View Transitions）

> W3C Candidate Recommendation Draft, 28 March 2024

- 媒体・日付: W3C「CSS View Transitions Module Level 1」（/TR/ の取得時点の版の表示）
- URL: https://www.w3.org/TR/css-view-transitions-1/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 規格の版の状態の表示。取得した /TR/ のページが 2024-03-28 の Candidate Recommendation Draft だった、という時点情報

### S143 W3C（Scroll-driven Animations）

> This version: https://www.w3.org/TR/2023/WD-scroll-animations-1-20230606/

- 媒体・日付: W3C「Scroll-driven Animations」（/TR/css-scroll-animations-1 相当。取得時点の版の表示）
- URL: https://www.w3.org/TR/scroll-animations-1/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 規格の版の URL（日付つき）。取得した /TR/ のページが 2023-06-06 の Working Draft（WD）の版だった、という時点情報。最新の版かは未確認

### S144 Jakob Nielsen

> Flash tends to degrade websites for three reasons: it encourages design abuse, it breaks with the Web's fundamental interaction principles, and it distracts attention from the site's core value.

- 媒体・日付: Nielsen Norman Group「Flash: 99% Bad」2000-10-29
- URL: https://www.nngroup.com/articles/flash-99-percent-bad/
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 批判の 3 つの理由（デザインの濫用・Web の基本的な操作原則からの逸脱・注意の分散）。2000 年の論評で、Flash という技術への批判。現在の CSS・JavaScript の動きの評価ではない

### S145 James Craig（WebKit）

> Richly creative animations were finally within reach, without incurring the security risk and battery cost associated with plug-ins.

- 媒体・日付: WebKit Blog「Responsive Design for Motion」2017-05-15（James Craig）
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: CSS の transform・animation が標準化されて、プラグインのセキュリティとバッテリーの負担なしに動きが作れるようになった、という WebKit 側の説明（実装者の立場）

### S146 Bramus（Chrome for Developers）

> The classic way to achieve these kinds of effects is to respond to scroll events on the main thread, which leads to two main problems: Modern browsers perform scrolling on a separate process and therefore deliver scroll events asynchronously.

- 媒体・日付: Chrome for Developers「Animate elements on scroll with Scroll-driven animations」2023-05-05（Bramus）
- URL: https://developer.chrome.com/docs/css-ui/scroll-driven-animations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 従来はスクロールイベントをメインスレッドで処理しており、ブラウザーがスクロールを別プロセスで行うためイベントが非同期に届き、スクロールと同期した滑らかな動きが難しい、という説明（引用は 2 つの問題の導入の文まで）

### S147 Google（Material Web のトークン）

> 'duration-extra-long1': if($exclude-hardcoded-values, null, 700ms), 'duration-extra-long2': if($exclude-hardcoded-values, null, 800ms), 'duration-extra-long3': if($exclude-hardcoded-values, null, 900ms), 'duration-extra-long4': if($exclude-hardcoded-values, null, 1000ms)
> 'duration-long1': if($exclude-hardcoded-values, null, 450ms), 'duration-long2': if($exclude-hardcoded-values, null, 500ms), 'duration-long3': if($exclude-hardcoded-values, null, 550ms), 'duration-long4': if($exclude-hardcoded-values, null, 600ms)

- 媒体・日付: material-components/material-web の生成ファイル tokens/versions/v0_192/_md-sys-motion.scss（Google Material 3 のデザインシステム v0.192・Platform: Web）
- URL: https://github.com/material-components/material-web/blob/main/tokens/versions/v0_192/_md-sys-motion.scss
- 取得日: 2026-11-15
- 検証区分: A
- 備考: extra-long1〜4 ＝ 700・800・900・1000 ms。同ファイルの long は 450〜600 ms。画面全体の大きな遷移向けの段階で、通常の UI 操作には長い（用途の説明は同ファイルに無く、本 skill の整理）

### S148 Rauno Freiberg

> Lightweight actions, such as displaying overlays, feel more natural to trigger during the swipe after an arbitrary amount of distance.
> The iOS App Switcher will never dismiss an app before the gesture ends.
> This makes sense to me because dismissing an app is destructive, and it wouldn't feel nice if the app were to dismiss in the middle of the swipe.

- 媒体・日付: Rauno Freiberg「Invisible Details of Interaction Design」（rauno.me。2023 年 7 月）。個人の随筆（自称）
- URL: https://rauno.me/craft/interaction-design
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 軽い操作（オーバーレイの表示など）は、スワイプの途中の一定の距離で発火したほうが自然、という観察。同記事は破壊的な操作は指を離したときに発火する、と続ける

### S149 MDN

> Animations such as scaling or panning large objects can be vestibular motion triggers.

- 媒体・日付: MDN「prefers-reduced-motion」（Content available under a Creative Commons license）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 拡大縮小や大きな物の移動は前庭の誘因になりうる
