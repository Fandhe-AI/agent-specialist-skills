# designer-apple 出典台帳（S51〜S65）

> `references/sources.md` から分けた。索引と S 番号の対応は [sources.md](../sources.md) にある。

## 引用の台帳（続き）

### S51 Apple（HIG Typography）

> Follow the recommended default and minimum text sizes for each platform — for both custom and system fonts — to ensure your text is legible on all devices.
> In general, avoid light font weights.
> Minimize the number of typefaces you use, even in a highly customized interface.
> If you need to display three or more lines of text, avoid tight leading even in areas where height is limited.
> You can use the constants defined in Font.Design to access all system fonts — don’t embed system fonts in your app or game.
> consider using a stacked layout where text appears above secondary items.
> Adjust font weight, size, and color as needed to emphasize important information and help people visualize hierarchy.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/app-settings.md`、`examples/business-dashboard.md`、`examples/hardware-ui.md`、`examples/motion-and-animation.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Typography」（変更履歴の最新: 2025-12-16）
- URL: https://developer.apple.com/design/human-interface-guidelines/typography
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 数値（原文の表）: iOS・iPadOS は本文の既定 17 pt・最小 11 pt。Dynamic Type の Large（既定）は Large Title 34 / 41 pt（強調 Bold）、Headline 17 / 22 pt（Semibold）、Body 17 / 22 pt、Title 1 は 28 / 34 pt、Title 2 は 22 / 28 pt、Title 3 は 20 / 25 pt、Subhead 15 / 20 pt、Footnote 13 / 18 pt、Caption 1 は 12 / 16 pt（いずれも既定の太さは Regular）。強調（emphasized）の太さは、Large Title・Title 1・Title 2 が Bold、Title 3・Headline から Caption 2 まで（Footnote を含む）が Semibold。watchOS・visionOS の最小は 12 pt。pt を CSS px へ等値換算できるとは原文に書かれていない。SF Pro の tracking の値（サイズごとの表）は本 skill の例では使わない（Web の他のフォントへ一般化する根拠を確認していない）。HIG のページ本文データ（JSON 版）を取得して照合

### S52 Apple（HIG Layout）

> Order content by relative importance.
> place the most important items near the top and leading side of the window or display
> Group related items to clearly express related information or functions.
> Use progressive disclosure to make layouts cleaner and easier to interact with.
> Differentiate controls from content.
> Don’t change your app’s functionality based on the space it occupies.
> display no more than three buttons that contain glyphs — or two buttons that contain text — in a row

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-settings.md`、`examples/business-dashboard.md`、`examples/hardware-ui.md`、`examples/web-landing-page.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Layout」（変更履歴の最新: 2026-09-09）
- URL: https://developer.apple.com/design/human-interface-guidelines/layout
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 最後の行は watchOS の節。iOS・iPadOS のマージンの pt 値は、取得した本文データに記載が無かった（tvOS のセーフエリア 60 / 80 pt などは tvOS 向けで、本 skill では使わない）。ページの本文データ（JSON 版）を取得して照合

### S53 Apple（HIG Color）

> Avoid relying solely on color to differentiate between objects, indicate interactivity, or communicate essential information.
> Avoid using the same color to mean different things.
> Apply color sparingly to the Liquid Glass material, and to symbols or text on the material.
> Avoid hard-coding system color values in your app.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/app-settings.md`、`examples/business-dashboard.md`、`examples/hardware-ui.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、`references/design-history.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Color」（変更履歴の最新: 2025-12-16）
- URL: https://developer.apple.com/design/human-interface-guidelines/color
- 取得日: 2026-11-15
- 検証区分: A
- 備考: システムカラーの RGB 値は表が本文データから取れなかったため、本 skill の例の色は全て本 skill の目安（出典なし）。HIG 自身も値のハードコードを避けるよう述べる

### S54 Apple（HIG Dark Mode）

> At a minimum, make sure the contrast ratio between colors is no lower than 4.5:1. For custom foreground and background colors, strive for a contrast ratio of 7:1, especially in small text.
> Avoid offering an app-specific appearance setting.
> Soften the color of white backgrounds.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-settings.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Dark Mode」（変更履歴の最新: 2024-08-06）
- URL: https://developer.apple.com/design/human-interface-guidelines/dark-mode
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 最低 4.5:1、小さい文字では 7:1 を目指す、という 2 つの水準を区別して使う

### S55 Apple（HIG Accessibility）

> Ideally, give people the option to enlarge text by at least 200 percent (or 140 percent in watchOS apps).
> Strive to meet the recommended minimum control size for each platform to ensure controls and menus are comfortable for all when tapping and clicking.
> it works well to add about 12 points of padding around elements that include a bezel. For elements without a bezel, about 24 points of padding works well around the element’s visible edges.
> Tightening animation springs to reduce bounce effects
> Replacing transitions in x-, y-, and z-axes with fades to avoid motion
> Avoiding animating into and out of blurs
> Convey information with more than color alone.
> Minimize use of time-boxed interface elements.
> Offer alternatives to gestures.
> Be cautious with fast-moving and blinking animations.
> Always ask for confirmation twice whenever people perform an action that’s difficult to recover from, such a deleting a file.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/app-settings.md`、`examples/business-dashboard.md`、`examples/hardware-ui.md`、`examples/motion-and-animation.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Accessibility」（変更履歴の最新: 2025-06-09）
- URL: https://developer.apple.com/design/human-interface-guidelines/accessibility
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 数値（原文の表）: 操作対象の既定 / 最小は iOS・iPadOS 44 x 44 / 28 x 28 pt、watchOS 44 x 44 / 28 x 28 pt、macOS 28 x 28 / 20 x 20 pt、tvOS 66 x 66 / 56 x 56 pt、visionOS 60 x 60 / 28 x 28 pt。コントラストの目安は WCAG AA に基づき、17 pt 以下は 4.5:1。Reduce Motion の節の箇条書き 3 件（「Tightening」「Replacing」「Avoiding」で始まる行。箇条書きの記号は除いた）。Reduce Transparency の独立した節は無い

### S56 Apple（HIG Motion）

> Add motion purposefully, supporting the experience without overshadowing it.
> Don’t add motion for the sake of adding motion.
> Make motion optional.
> Aim for brevity and precision in feedback animations.
> In apps, generally avoid adding motion to UI interactions that occur frequently.
> Let people cancel motion.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/app-settings.md`、`examples/business-dashboard.md`、`examples/motion-and-animation.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Motion」（変更履歴の最新: 2025-09-09）
- URL: https://developer.apple.com/design/human-interface-guidelines/motion
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 確認事項: Motion のページ全文に、UI アニメーションの所要時間（秒・ms）の推奨値は無い。数値があるのはゲームのフレームレート（30〜60 fps）と visionOS の揺れの周波数（約 0.2 Hz を避ける）のみで、本 skill では使わない。したがって examples の秒数はすべて本 skill の目安（出典なし）

### S57 Apple（HIG Buttons）

> As a general rule, a button needs a hit region of at least 44x44 pt
> Always include a press state for a custom button.
> Keep the number of prominent buttons to one or two per view.
> Use style — not size — to visually distinguish the preferred choice among multiple options.
> consider starting the label with a verb to help convey the button’s action

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/app-settings.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Buttons」
- URL: https://developer.apple.com/design/human-interface-guidelines/buttons
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 原文は 44x44 pt（visionOS は 60x60 pt）。Accessibility ページの表（S55）は既定 44 x 44・最小 28 x 28 pt と別の水準なので、本 skill の例では出典を区別して書く。CSS px への換算は原文に無い

### S58 Apple（HIG Writing）

> Prioritize clarity and avoid the temptation to be too cute or clever with your labels.
> Begin with language like “Get Started” to indicate you’re starting a flow.
> display it as close to the problem as possible, avoid blame, and be clear about what someone can do to fix it.
> Interjections like “oops!” or “uh-oh” are typically unnecessary and can sound insincere.
> Avoid using we altogether because it may be unclear who the “we” in question refers to.
> Avoid robotic error messages with no helpful information, like “Invalid name.”
> Provide clear next steps on any blank screens.
> Remember that empty states are usually temporary, so don’t show crucial information that could then disappear.
> Describe what it does when turned on, and people can infer the opposite.
> If you’re trying to convey more than one idea, consider breaking up the text onto multiple screens, and think about the flow of information across those screens.
> For links, avoid using “Click here” in favor of more descriptive words or phrases, such as “Learn more about UX Writing.”
> Use possessive pronouns sparingly.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/app-settings.md`、`examples/hardware-ui.md`、`examples/motion-and-animation.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Writing」（変更履歴の最新: 2025-12-16）
- URL: https://developer.apple.com/design/human-interface-guidelines/writing
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 最後の行はスライドの例への転用（アプリ画面向けの記述を、本 skill がスライドへ当てた）。HIG に「Empty states」専用のページは見つからなかった。空状態の指針は Writing の記述に含まれる

### S59 Apple（HIG Charts）

> An effective chart highlights a few key pieces of information in a dataset, helping people gain insights and make decisions.
> Summarize the main message of your chart to help make it approachable and useful for everyone.
> Avoid relying solely on color to differentiate between different pieces of data or communicate essential information in a chart.
> Let people interact with the data when it makes sense, but don’t require interaction to reveal critical information.
> Make every chart in your app accessible.
> bar charts can work well when you use zero for the lower bound of the Y axis
> Prefer familiar sequences of values in the tick and grid-line labels for an axis.
> Too many grid lines can be visually overwhelming, distracting people from the data; too few grid lines can make it difficult to estimate a mark’s value.
> Avoid using subjective terms.
> using “June 6” is clearer than using “6/6”
> In contrast, defining a lower bound of zero can sometimes make meaningful differences between values more difficult to discern.
> Typically, you want the data itself to be most prominent, while letting the descriptions and axes provide additional context without competing with the data.
> similarly, spelling out “60 minutes” or “60 meters” is clearer than using the abbreviation “60m.”

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/business-dashboard.md`、`examples/slides-presentation.md`、`references/design-history.md`、`references/design-history-eras.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Charts」
- URL: https://developer.apple.com/design/human-interface-guidelines/charts
- 取得日: 2026-11-15
- 検証区分: A
- 備考: HIG にダッシュボード専用のページは見つからなかった。業務ダッシュボードの例は、Charts・Charting data に Layout・Typography を転用した、本 skill の整理

### S60 Apple（HIG Charting data）

> Not every collection of data needs to be displayed in a chart.
> Keep a chart simple, letting people choose when they want additional details.
> Maintain continuity among multiple charts that use the same data.
> Although a descriptive headline or summary can make a chart more accessible, it doesn’t take the place of accessibility labels.
> consider offering the data in other ways, such as in a list or table that people can scroll, search, and sort.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/business-dashboard.md`、SKILL.md（制作時の指針）
- 媒体・日付: Apple Human Interface Guidelines「Charting data」（変更履歴は 2022-09-23 の新規ページのみ）
- URL: https://developer.apple.com/design/human-interface-guidelines/charting-data
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Patterns のページ

### S61 Apple（HIG Feedback）

> The most effective feedback tends to match the significance of the information to the way it’s delivered.
> Make sure all feedback is accessible.
> Alerts can lose their impact if you use them too often or to deliver unimportant information.
> because people typically expect their action or task to succeed, they only need to know when it doesn’t.
> it often works well to display status information in a passive way so that people can view it when they need it.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/app-empty-and-error-states.md`、`examples/app-onboarding.md`、`examples/business-dashboard.md`、`examples/hardware-ui.md`、`examples/motion-and-animation.md`
- 媒体・日付: Apple Human Interface Guidelines「Feedback」
- URL: https://developer.apple.com/design/human-interface-guidelines/feedback
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 重要度に合わせた通知の強さ、成功の確認の要否

### S62 Apple（HIG Branding）

> Apply your app’s accent color judiciously.
> Ensure branding always defers to content.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/web-landing-page.md`
- 媒体・日付: Apple Human Interface Guidelines「Branding」
- URL: https://developer.apple.com/design/human-interface-guidelines/branding
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ブランド色は主要操作・状態表示に絞る

### S63 Apple（HIG Launching）

> Launch instantly.
> Restore the previous state when your app restarts so people can continue where they left off.
> A launch screen’s sole function is to enhance the perception of your experience as quick to launch and immediately ready to use.
> Don’t advertise.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/app-onboarding.md`、`examples/hardware-ui.md`
- 媒体・日付: Apple Human Interface Guidelines「Launching」
- URL: https://developer.apple.com/design/human-interface-guidelines/launching
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 起動画面は宣伝の場ではない、という節の記述

### S64 Apple（HIG Loading）

> The best content-loading experience finishes before people become aware of it.
> Show something as soon as possible.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/app-empty-and-error-states.md`、`examples/motion-and-animation.md`
- 媒体・日付: Apple Human Interface Guidelines「Loading」
- URL: https://developer.apple.com/design/human-interface-guidelines/loading
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 読み込み中は、まず何かを表示する

### S65 Apple（HIG Materials）

> Don’t use Liquid Glass in the content layer.
> Use Liquid Glass effects sparingly.
> If the underlying content is bright, consider adding a dark dimming layer of 35% opacity.
> Thicker materials, which are more opaque, can provide better contrast for text and other elements with fine features.
> Instead, use standard materials for elements in the content layer, such as app backgrounds.

- 本体掲載: いいえ（要旨・数値として使用）
- 使用箇所: `examples/anti-pattern-apple-look.md`、`examples/business-dashboard.md`、`examples/slides-presentation.md`、`examples/web-landing-page.md`
- 媒体・日付: Apple Human Interface Guidelines「Materials」
- URL: https://developer.apple.com/design/human-interface-guidelines/materials
- 取得日: 2026-11-15
- 検証区分: A
- 備考: S30 と同じページの追加引用。35% の dimming layer は clear バリアントの Liquid Glass 向けの記述で、Web の一般の文字下地へそのまま当てはめる値ではない（本 skill の例は「下地を暗くして読めるようにする」考え方の参照のみ）
