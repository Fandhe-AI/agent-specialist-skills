# designer-interaction 出典台帳: Apple の HIG と Web 標準（MDN・WebKit・Chrome・W3C CSS）（S62〜S93）

[sources.md](../sources.md) から分けた台帳の一部。S62〜S93 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S62 Apple（HIG）

> Add motion purposefully, supporting the experience without overshadowing it.

- 媒体・日付: Apple Human Interface Guidelines「Motion」（本文データ JSON を取得。ページに改訂日の記載なし）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きは目的をもって、体験を支えるものに

### S63 Apple（HIG）

> Don’t add motion for the sake of adding motion. Gratuitous or excessive animation can distract people and may make them feel disconnected or physically uncomfortable.

- 媒体・日付: Apple Human Interface Guidelines「Motion」（本文データ JSON を取得。ページに改訂日の記載なし）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きのための動きは気を散らし、不快にさせうる

### S64 Apple（HIG）

> Not everyone can or wants to experience the motion in your app or game, so it’s essential to avoid using it as the only way to communicate important information.

- 媒体・日付: Apple Human Interface Guidelines「Motion」（本文データ JSON を取得。ページに改訂日の記載なし）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きを重要な情報の唯一の伝達手段にしない

### S65 Apple（HIG）

> if someone reveals a view by sliding it down from the top, they don’t expect to dismiss the view by sliding it to the side.

- 媒体・日付: Apple Human Interface Guidelines「Motion」（本文データ JSON を取得。ページに改訂日の記載なし）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 出し方と消し方の動きの対応（空間の一貫性）

### S66 Apple（HIG）

> Aim for brevity and precision in feedback animations.

- 媒体・日付: Apple Human Interface Guidelines「Motion」（本文データ JSON を取得。ページに改訂日の記載なし）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: フィードバックの動きは短く、的確に。HIG に所要時間の数値は無い

### S67 Apple（HIG）

> In apps, generally avoid adding motion to UI interactions that occur frequently.

- 媒体・日付: Apple Human Interface Guidelines「Motion」（本文データ JSON を取得。ページに改訂日の記載なし）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 頻繁な操作に動きを足さない。Emil の "never"（S33）より穏やか

### S68 Apple（HIG）

> As much as possible, don’t make people wait for an animation to complete before they can do anything, especially if they have to experience the animation more than once.

- 媒体・日付: Apple Human Interface Guidelines「Motion」（本文データ JSON を取得。ページに改訂日の記載なし）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きの完了を待たせない。特に繰り返し見る動き

### S69 Apple（HIG）

> Generative models typically take longer to produce a result, so design a loading experience or generate in the background while a person uses another part of the app.

- 媒体・日付: Apple Human Interface Guidelines「Generative AI」（本文データ JSON を取得）
- URL: https://developer.apple.com/design/human-interface-guidelines/generative-ai
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 生成 AI は結果が出るまで長い。読み込み体験を設計するか、背景で生成する

### S70 Apple（HIG）

> Specific feedback reduces uncertainty and makes waiting feel purposeful.

- 媒体・日付: Apple Human Interface Guidelines「Generative AI」（本文データ JSON を取得）
- URL: https://developer.apple.com/design/human-interface-guidelines/generative-ai
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 「Processing...」でなく具体的な処理名を出す（直前の例示を含む）

### S71 Apple（HIG）

> Avoid automating destructive actions, like deleting photos, and actions that are hard to undo, like making a purchase on a person’s behalf.

- 媒体・日付: Apple Human Interface Guidelines「Generative AI」（本文データ JSON を取得）
- URL: https://developer.apple.com/design/human-interface-guidelines/generative-ai
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 破壊的・取り消しにくい操作を AI に自動化させない

### S72 Apple（HIG）

> it’s crucial to highlight the result of each undo and redo to keep people from thinking that the action had no effect, which can lead them to perform it repeatedly.

- 媒体・日付: Apple Human Interface Guidelines「Undo and redo」（本文データ JSON を取得）
- URL: https://developer.apple.com/design/human-interface-guidelines/undo-and-redo
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 取り消しの結果を見せないと、効かなかったと思って繰り返してしまう

### S73 Apple（WWDC18 Session 803 の Chan）

> Think about how hard it would be to use any tool, or play an instrument, or do anything in the physical world, if there was a delay to using it?

- 媒体・日付: Apple「Designing Fluid Interfaces」WWDC18 Session 803（公式トランスクリプト。発表者は冒頭で名乗る Chan。Apple の Human Interface チーム）
- URL: https://developer.apple.com/videos/play/wwdc2018/803/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 道具の遅延という喩え。口頭発言を文字にしたもので、書き起こしの精度に依存する

### S74 Apple（WWDC18 Session 803 の Chan）

> Next, we want to allow for constant redirection and interruption.

- 媒体・日付: Apple「Designing Fluid Interfaces」WWDC18 Session 803（公式トランスクリプト。発表者は冒頭で名乗る Chan。Apple の Human Interface チーム）
- URL: https://developer.apple.com/videos/play/wwdc2018/803/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 操作の途中での方向転換・中断を許す、という流動的な UI の原則の 1 つ

### S75 Apple（WWDC18 Session 803 の Chan）

> So, it's not that our interfaces should be fluid, it's that we're fluid, and our interfaces need to be able to respond to that.

- 媒体・日付: Apple「Designing Fluid Interfaces」WWDC18 Session 803（公式トランスクリプト。発表者は冒頭で名乗る Chan。Apple の Human Interface チーム）
- URL: https://developer.apple.com/videos/play/wwdc2018/803/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 流動性は人の側の性質で、UI はそれに応じる、という発言

### S76 MDN

> The prefers-reduced-motion CSS media feature is used to detect if a user has enabled a setting on their device to minimize the amount of non-essential motion.

- 媒体・日付: MDN「prefers-reduced-motion」（Content available under a Creative Commons license）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: OS の「動きを減らす」設定を検出するメディア特徴。ページの Baseline の表示は取得時点で「Widely available（2020 年 1 月から全ブラウザー）」

### S77 MDN

> Baseline Widely available This feature is well established and works across many devices and browser versions. It’s been available across browsers since January 2020.

- 媒体・日付: MDN「prefers-reduced-motion」（Content available under a Creative Commons license）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 対応状況（2026-11-15 取得時点の MDN の記載）

### S78 Thomas Steiner（web.dev）

> Vestibular (inner ear) disorder reactions include dizziness, nausea, and migraine headaches, and sometimes require bed rest to recover.

- 媒体・日付: web.dev「prefers-reduced-motion: Sometimes less movement is more」（最終更新 2019-03-11）
- URL: https://web.dev/articles/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 前庭障害の反応の説明。動きを減らすことは一部の利用者にとって医療上の必要

### S79 Thomas Steiner（web.dev）

> Applications themselves can and should honor this setting, too, and remove all unnecessary animations.

- 媒体・日付: web.dev「prefers-reduced-motion: Sometimes less movement is more」（最終更新 2019-03-11）
- URL: https://web.dev/articles/prefers-reduced-motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: アプリ側も設定を尊重し、不要な動きを取り除く

### S80 James Craig（WebKit）

> Included in the iOS accessibility settings is a switch titled “Reduce Motion.” It was added in iOS 7 to allow users the ability to disable parallax and app launching animations.

- 媒体・日付: WebKit Blog「Responsive Design for Motion」2017-05-15（James Craig）
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: iOS 7 で Reduce Motion が追加され、視差とアプリ起動の動きを切れるようにした、という WebKit 側の説明

### S81 James Craig（WebKit）

> In 2013, Apple released iOS 7, which included heavy use of animated parallax, dimensionality, motion offsets, and zoom effects.

- 媒体・日付: WebKit Blog「Responsive Design for Motion」2017-05-15（James Craig）
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2013 年の iOS 7 で動きの多用が一気に広まり、後に設定が必要になった、という流れの記述（書き手は WebKit の開発者で、Apple の公式声明ではない）

### S82 James Craig（WebKit）

> The prefers-reduced-motion media feature was first proposed to the CSS Working Group in 2014, alongside the release of the iOS API.

- 媒体・日付: WebKit Blog「Responsive Design for Motion」2017-05-15（James Craig）
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: メディア特徴は 2014 年に CSS WG へ提案され、WebKit は 2017 年に対応した

### S83 James Craig（WebKit）

> CSS transforms and animations were proposed by WebKit engineers nearly a decade ago as an abstraction of Core Animation concepts wrapped in a familiar CSS syntax.

- 媒体・日付: WebKit Blog「Responsive Design for Motion」2017-05-15（James Craig）
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: CSS の transform・animation は WebKit の開発者が提案した（2017 年の記事で「約 10 年前」）。2007 年の WebKit Blog（S84）と整合

### S84 Dave Hyatt（WebKit）

> The simplest kind of animation that we’ve added support for is called a transition.

- 媒体・日付: WebKit Blog「CSS Animation」2007-10-31（Dave Hyatt）
- URL: https://webkit.org/blog/138/css-animation/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: CSS の transition を Web に導入した最初期の公式な説明。transition-property・duration・timing-function の 3 要素を同記事が述べる

### S85 W3C（CSS Transitions）

> This document introduces new CSS features to enable implicit transitions, which describe how CSS properties can be made to change smoothly from one value to another over a given duration.

- 媒体・日付: W3C「CSS Transitions Module Level 1」Working Draft 2026-01-08（取得時点の版）
- URL: https://www.w3.org/TR/css-transitions-1/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 規格の目的の記述。規格は Working Draft の段階（版の状態は取得時点の記載）

### S86 MDN

> Animations that involve transitioning between two states are often called implicit transitions as the states in between the start and final states are implicitly defined by the browser.

- 媒体・日付: MDN「Using CSS transitions」
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Transitions/Using
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2 つの状態の間をブラウザーが補う動きを implicit transitions と呼ぶ

### S87 MDN

> View transitions are a popular design choice for reducing users' cognitive load, helping them stay in context, and reducing perceived loading latency as they move between states or views of an application.

- 媒体・日付: MDN「View Transition API」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 画面遷移の演出が認知負荷・文脈の維持・体感遅延の軽減に使われる、という MDN の記述（効果の実験ではない）

### S88 Chrome for Developers

> A thumbnail image on a product listing page that transitions into a full-size product image on the product detail page.

- 媒体・日付: Chrome for Developers「View transitions」（最終更新 2024-04-14）
- URL: https://developer.chrome.com/docs/web-platform/view-transitions
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 一覧のサムネイルから詳細の大きな画像への遷移。記事一覧から詳細への遷移の例に使える

### S89 Chrome for Developers

> Same-document view transitions are supported in Chrome from Chrome 111.

- 媒体・日付: Chrome for Developers「View transitions」（最終更新 2024-04-14）
- URL: https://developer.chrome.com/docs/web-platform/view-transitions
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 同一文書の view transition は Chrome 111 から。他ブラウザーの対応は同記事の範囲で確認していない。対応状況は時点情報

### S90 Bramus（Chrome for Developers）

> A scroll-driven animation is linked to the scroll position of a scroll container.

- 媒体・日付: Chrome for Developers「Animate elements on scroll with Scroll-driven animations」2023-05-05（Bramus）
- URL: https://developer.chrome.com/docs/css-ui/scroll-driven-animations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: スクロール連動アニメーションの定義

### S91 MDN

> The @starting-style CSS at-rule is used to define starting values for properties set on an element that you want to transition from when the element receives its first style update, i.e., when an element is first displayed on a previously loaded page.
> Baseline 2024 Newly available Since August 2024, this feature works across the latest devices and browser versions.

- 媒体・日付: MDN「@starting-style」
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 要素の初回表示時の遷移の開始値を決める at-rule。取得時点の MDN の Baseline 表示は「2024 Newly available（2024 年 8 月から）」

### S92 MDN

> The Popover API provides developers with a standard, consistent, flexible mechanism for displaying popover content on top of other page content.
> Baseline 2025 Newly available * Since January 2025, this feature works across the latest devices and browser versions.

- 媒体・日付: MDN「Popover API」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/Popover_API
- 取得日: 2026-11-15
- 検証区分: A
- 備考: popover の標準の仕組み。取得時点の MDN の Baseline 表示は「2025 Newly available（2025 年 1 月から）」

### S93 Chrome for Developers

> You need to add scripting to manage focus, open and close states, accessible hooks into the components, keyboard bindings to enter and exit the experience

- 媒体・日付: Chrome for Developers「Introducing the popover API」（最終更新 2023-05-23）
- URL: https://developer.chrome.com/blog/introducing-popover-api
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 自前の popover に必要だった実装（フォーカス・開閉・キーボード）を、自前で実装する負担として挙げる箇所。標準の popover 属性が肩代わりする、という同記事の説明の前提
