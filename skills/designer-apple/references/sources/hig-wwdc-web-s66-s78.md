# designer-apple 出典台帳（S66〜S78）

> `references/sources.md` から分けた。索引と S 番号の対応は [sources.md](../sources.md) にある。

## 引用の台帳（続き）

### S66 Apple（WWDC20 Session 10175 “The details of UI typography”）

> Text styles are a set of predefined combinations of a system font weight, a point size value and a leading value.
> you can use the tight and loose leading variants of text styles. In iOS and macOS, tight leading decreases the line height by two points, while loose leading increases the line spacing by two points.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/web-landing-page.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: WWDC20 Session 10175
- URL: https://developer.apple.com/videos/play/wwdc2020/10175/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 数値: tight は -2 pt、loose は +2 pt（iOS・macOS）。公式セッションのトランスクリプトを取得して照合。トランスクリプトの時刻は約 1 分単位の近似のため台帳には記載しない

### S67 Apple（WWDC23 Session 10158 “Animate with springs”）

> So springs are the only type of animation that maintains continuity both for static cases and cases with an initial velocity.
> But a spring animation doesn’t only mean a bouncy animation.
> a spring animation uses the velocity it had when it was retargeted as the initial velocity towards its new destination and this same velocity preservation makes these kind of interruptions feel smooth and natural.
> With an ease in and out animation, it does animate to the end, but its motion jerks to a halt as the gesture ends.
> A bounce of 0 feels like a smooth, gradual change.
> But you should be cautious about using values higher than around 0.4, since they may feel too exaggerated for a UI element.
> When you’re not sure, use a spring with bounce 0, which is also what you get if you don’t specify the bounce.
> Because of its unpredictable nature, you shouldn’t wait for the settling duration for user-facing changes.
> it’s generally best to start by finding a duration value that gives a pacing that you like.
> Linear animations can be useful as a specialized tool in some places, like a repeating spinning indicator, but otherwise you should be cautious about using them, especially for movement

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/motion-and-animation.md`、SKILL.md（制作時の指針）
- 媒体・日付: WWDC23 Session 10158
- URL: https://developer.apple.com/videos/play/wwdc2023/10158/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 数値: bounce は -1.0 から 1.0、約 0.15 で控えめ、約 0.3 で明確な弾み、約 0.4 超は UI には誇張。duration の具体値は同セッションに無い。公式トランスクリプトを取得して照合。CSS の transition が速度を引き継がない、という主張は、この出典ではなく本 skill の整理

### S68 Apple（WWDC18 Session 803 “Designing Fluid Interfaces”、追加の引用）

> Everything needs to respond instantly.
> Next, we want to allow for constant redirection and interruption.
> The second property is response.
> So, we recommend starting with 100% damping, or no overshoot when you’re tuning elastic behaviors.
> Because the tap doesn’t have any momentum in the direction of the presentation of Now Playing, we use 100% damping to make sure it doesn’t overshoot.
> and so we use 80% damping to have a little bit of bounce and squish, making the gesture a lot more satisfying.
> You should remember that bounciness needs to be purposeful.
> we end up with this projected position where it could go if we scrolled it there.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/motion-and-animation.md`、SKILL.md（制作時の指針）
- 媒体・日付: WWDC18 Session 803（S29 と同じセッションの追加引用）
- URL: https://developer.apple.com/videos/play/wwdc2018/803/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 数値: 弾み調整の開始値は damping 100%（オーバーシュート無し）。Music の Now Playing は、タップで開く場合 100%、スワイプで閉じる場合 80%。damping・response を物理量（周期・減衰比）へ写す計算式は Apple の定義ではなく、本 skill の実装例

### S69 Apple（WWDC25 Session 356 “Get to know the new design system”）

> Instead of relying on decoration, hierarchy should be expressed through layout and grouping.
> concentric shapes calculate their radius by subtracting padding from the parent’s.
> Capsules use a radius that’s half the height of the container.
> Typography has been refined to strengthen clarity and structure, now bolder and left-aligned to improve readability in key moments like alerts and onboarding.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-onboarding.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: WWDC25 Session 356
- URL: https://developer.apple.com/videos/play/wwdc2025/356/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 最後の行の適用範囲はアラートやオンボーディングなどの場面で、あらゆる見出しへ一般化しない。公式トランスクリプトを取得して照合

### S70 Apple（WWDC26 Session 251 “Communicate your brand identity on iOS”）

> Conceptually, the content layer is the best opportunity to express your brand identity.
> people don’t need to be reminded which app they’re using.
> but they also improve interaction by connecting the tap target to the transition state.
> But delayed load times or dropped frames translate poorly to peoples perception of your app, even if they couldn’t pinpoint exactly why.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/motion-and-animation.md`、`examples/web-landing-page.md`
- 媒体・日付: WWDC26 Session 251
- URL: https://developer.apple.com/videos/play/wwdc2026/251/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 原文は iOS アプリ向け。Web や LP への適用は、本 skill の転用。原文の綴り（peoples）はそのまま。公式トランスクリプトを取得して照合

### S71 Apple（WWDC25 Session 219 “Meet Liquid Glass”、追加の引用）

> Tinting should only be used to bring emphasis to primary elements and actions in the UI.
> Avoid tinting all your elements.
> When every element is tinted, nothing stands out, and it can be confusing.
> If you want to imbue color into your app, do it in the content layer instead.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-onboarding.md`、`examples/business-dashboard.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: WWDC25 Session 219（S30 と同じセッションの追加引用）
- URL: https://developer.apple.com/videos/play/wwdc2025/219/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 色を付けるのは主要な要素に限る、という節。公式トランスクリプトを取得して照合

### S72 W3C（WCAG 2.2）

> The visual presentation of text and images of text has a contrast ratio of at least 4.5:1
> The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s)
> The size of the target for pointer inputs is at least 24 by 24 CSS pixels
> Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.
> text can be resized without assistive technology up to 200 percent without loss of content or functionality.
> at a width equivalent to 320 CSS pixels
> Motion animation triggered by interaction can be disabled, unless the animation is essential to the functionality or the information being conveyed.
> starts automatically, lasts more than five seconds, and is presented in parallel with other content
> anything that flashes more than three times in any one second period

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/app-settings.md`、`examples/business-dashboard.md`、`examples/hardware-ui.md`、`examples/motion-and-animation.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、`references/design-history.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: W3C Recommendation, 2024-12-12（Web Content Accessibility Guidelines 2.2）
- URL: https://www.w3.org/TR/WCAG22/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 順に 1.4.3 Contrast (Minimum)（AA。大きい文字は 3:1。large-scale は 18 pt または太字 14 pt 以上）、1.4.11 Non-text Contrast（AA）、2.5.8 Target Size (Minimum)（AA）、1.4.1 Use of Color（A）、1.4.4 Resize Text（AA）、1.4.10 Reflow（AA。横幅 320 CSS px）、2.3.3 Animation from Interactions（AAA）、2.2.2 Pause, Stop, Hide（A。5 秒）、2.3.1 Three Flashes or Below Threshold（A）。2.5.5 Target Size (Enhanced)（AAA）は 44 by 44 CSS pixels。1.4.12 Text Spacing の 1.5 倍などは、ユーザーが上書きしても壊れない要件で、推奨の行間ではない。コントラスト比の計算は WCAG の相対輝度の式を用いて本 skill が行った

### S73 MDN Web Docs（CSS のメディア機能）

> The prefers-reduced-motion CSS media feature is used to detect if a user has enabled a setting on their device to minimize the amount of non-essential motion.
> The prefers-color-scheme CSS media feature is used to detect if a user has requested light or dark color themes.
> The prefers-contrast CSS media feature is used to detect whether the user has requested the web content to be presented with a lower or higher contrast.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/motion-and-animation.md`、`examples/web-landing-page.md`、`references/design-history.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: MDN「prefers-reduced-motion」「prefers-color-scheme」「prefers-contrast」
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion（ほか prefers-color-scheme / prefers-contrast）
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 各ページに Baseline「Widely available」の表示を確認した（prefers-reduced-motion と prefers-color-scheme は 2020 年 1 月以降、prefers-contrast は 2022 年 5 月以降）。prefers-reduced-transparency は「Limited availability」で Baseline ではなく、本 skill では使わない

### S74 MDN Web Docs（font-family）

> As the name implies, system-ui is intended to make UI elements look like native apps, and not for typesetting large paragraphs of text.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/slides-presentation.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: MDN「font-family」（ページ最終更新 2026-10-21）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/font-family
- 取得日: 2026-11-15
- 検証区分: A
- 備考: system-ui の位置づけ

### S75 WebKit Blog “Using the System Font in Web Content”（2015-07-27）

> using the platform’s system font, which is possible on iOS and OS X by using the -apple-system CSS value for the “font-family” CSS property.
> On platforms which do not support -apple-system, the browser will simply fall back to the next item in the font-family fallback list.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/web-landing-page.md`
- 媒体・日付: WebKit Blog, 2015-07-27
- URL: https://webkit.org/blog/3709/using-the-system-font-in-web-content/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2015 年の古い記事で、system-ui ではなく -apple-system を述べる。現行の推奨フォントスタック（system-ui, -apple-system, ... の並び）を示す Apple 公式の文書は確認できていない

### S76 Apple Developer「Fonts」（San Francisco フォントのライセンス文面）

> THE APPLE SAN FRANCISCO FONT IS TO BE USED SOLELY FOR CREATING MOCK-UPS OF USER INTERFACES TO BE USED IN SOFTWARE PRODUCTS RUNNING ON APPLE’S iOS, OS X OR tvOS OPERATING SYSTEMS, AS APPLICABLE.
> You may not embed the Apple Font in any software programs or other products.
> you may not make the Apple Font available over a network where it could be run or used by multiple computers at the same time.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/slides-presentation.md`、`examples/web-landing-page.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Developer「Fonts」ページに埋め込まれたライセンス本文（2026-11-15 時点）
- URL: https://developer.apple.com/fonts/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 字面どおりに読む限り、SF を Web フォントとしてサイトへ配信する使い方は許諾されていないと読める。ただし、このページの本文は iOS・OS X・tvOS 向けと明記された旧版で、現行の SF Pro のダウンロードに同梱されるライセンスは未確認。法的な解釈は本 skill の範囲外で、法務の確認事項。結論は「SF Pro のフォントファイルを Web へ配信せず、system-ui 等で端末のシステムフォントを参照する」に留める。Apple Developer Forums の「使える」とする返信の要約は、スレッド本文を未取得のため根拠にしない（区分 B）

### S77 Apple（HIG Settings、追加の引用）

> Aim to provide default settings that give the best experience to the largest number of people.
> Although people appreciate having control over an app or game, too many settings can make the experience feel less approachable, while also making it hard to find a particular setting.
> Respect people’s systemwide settings and avoid including redundant versions of them in your custom settings area.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/app-onboarding.md`、`examples/app-settings.md`、`examples/motion-and-animation.md`
- 媒体・日付: Apple Human Interface Guidelines「Settings」（S24 と同じページの追加引用）
- URL: https://developer.apple.com/design/human-interface-guidelines/settings
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 設定の数・既定値・端末全体の設定との重複

### S78 Apple（HIG Onboarding、追加の引用）

> Teach through interactivity.
> Consider providing a collection of context-specific tips instead of a single onboarding flow.
> Otherwise, present a permission request when people first access the specific function that relies on private data or resources.
> Prefer letting people experience your app or game before prompting them for ratings or purchases.
> Keep onboarding content focused on the experience you provide.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/app-onboarding.md`
- 媒体・日付: Apple Human Interface Guidelines「Onboarding」（S16 と同じページの追加引用）
- URL: https://developer.apple.com/design/human-interface-guidelines/onboarding
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 許可の依頼の時機、体験の前に評価や購入を求めない
