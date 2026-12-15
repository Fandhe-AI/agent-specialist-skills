# designer-material 出典台帳: 現行の Material 3・Android（S14〜S33）

[sources.md](../sources.md) から分けた台帳の一部。S14〜S33 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S14 Google（Android 12 の紹介記事、Keyword ブログ）

> When you change your wallpaper, the entire Android 12 experience changes to match its colors, thanks to advanced color extraction algorithms and the gorgeous Material You design.

- 媒体・日付: 2021-10-19（Android 12 の提供開始時の記事。Material You の発表自体は 2021 年 5 月の Google I/O）
- URL: https://blog.google/products-and-platforms/platforms/android/android-12/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: dynamic color の消費者向けの説明（壁紙の色抽出で全体の配色が変わる）。5 月の発表文そのものではない。

### S15 Dave Burke（Android Developers Blog「What’s new in Android 12 Beta」）

> starting with the most significant UI update to Android yet, created with a design language that we call Material You.

> we’re unifying our software and hardware ecosystems under a single design language called Material You

- 媒体・日付: 2021-05-18（Google I/O 2021 の当日）
- URL: https://android-developers.googleblog.com/2021/05/whats-new-in-android-12-beta.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Material You の発表時の公式文言（Android 12 Beta 1）。ソフトウェア・ハードウェア・Material Design チームの協働で、単一のデザイン言語に統一する、と述べる。「Material You」は M3 の別名として語られることが多いが、この記事は M3 という呼称を使っていない（本文で確認した範囲）。

### S16 Android Developers「Use the device colors (Dynamic Color)」

> Dynamic Color, which was added in Android 12, enables users to personalize their devices to align tonally with the color scheme of their personal wallpaper or through a selected color in the wallpaper picker.

> Android 12 added the Tonal Spot variant, followed by the Neutral, Vibrant Tonal, and Expressive variants in Android 13.

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://developer.android.com/develop/ui/views/theming/dynamic-colors
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Dynamic Color は Android 12 で追加（壁紙・選択色から配色を生成）、バリアントは Android 12 の Tonal Spot、Android 13 で Neutral・Vibrant Tonal・Expressive が追加。

### S17 material-foundation / material-color-utilities（README）

> Historically, teams hand-picked many colors to cover all UI use cases.

> A new color space (hue, chrome, tone) based on CAM16 x L*, that accounts for viewing conditions

> Interpolate, harmonize, animate, and gradate colors in HCT

> Measure contrast, obtain contrastful colors

- 媒体・日付: 2026-11-15 取得時点の README
- URL: https://raw.githubusercontent.com/material-foundation/material-color-utilities/main/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: HCT（hue・chroma・tone）色空間と、色の手選びから生成へという位置づけ。README の原文は「hue, chrome, tone」（chroma の誤記とみられる。原文のまま）。3・4 番目の引用は README の部品表の行（blend は HCT での色の補間・調和、contrast は対比の測定と対比のある色の取得）で、色の生成後にコントラストを測る関数が README に存在することの根拠。全パレットで WCAG を満たす保証は述べていない。Markdown の生ファイルで、タグ除去はせず空白の正規化のみで照合した。

### S18 material-components-android（Color theming、docs）

> We provide three accent color groups (Primary, Secondary, Tertiary), each with 4-5 color roles that you can customize to represent your brand color

> Surface | colorSurface | neutral98 | m3_ref_palette_dynamic_neutral_variant98 | system_surface_light | neutral6 | m3_ref_palette_dynamic_neutral_variant6 | system_surface_dark

> Color role | Android attribute | Light baseline | Light dynamic 31-33 | Light dynamic 34+ | Dark baseline | Dark dynamic 31-33 | Dark dynamic 34+

- 媒体・日付: 2026-11-15 取得時点（master ブランチ）
- URL: https://raw.githubusercontent.com/material-components/material-components-android/master/docs/theming/Color.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: アクセント 3 群（Primary・Secondary・Tertiary）× 各 4〜5 のロールという構造（1 番目の引用）。2 番目の引用は Surface の行、3 番目の引用は同じ表の見出し行（表は 8 列で、dynamic は 31-33 と 34+ の 2 列ずつ）。見出し行と突き合わせると、Surface の Light baseline は neutral98、Dark baseline は neutral6（palette の neutral の 98 と 6 の指定。16 進値ではない）。末尾の数字を tone と読むのは本 skill の読みで、原文にその説明は無い。Views 版ライブラリの文書（S28 の保守モードと併読）。Markdown の生ファイルで空白の正規化のみ。

### S19 Android Developers「Material Design 3 in Compose」

> An M3 theme contains the following subsystems: color scheme, typography and shapes

> The foundation of a color scheme is the set of five key colors. Each of these colors relate to a tonal palette of 13 tones, which are used by Material 3 components.

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://developer.android.com/develop/ui/compose/designsystems/material3
- 取得日: 2026-11-15
- 検証区分: A
- 備考: M3 のテーマは color scheme・typography・shapes の 3 つ。配色の土台は 5 つのキーカラーと、各 13 トーンの tonal palette。

### S20 Android Developers「Material Design 3 in Compose」（ダークテーマ）

> To support light and dark themes, use isSystemInDarkTheme

> Dynamic color is the key part of Material You, in which an algorithm derives custom colors from a user’s wallpaper to be applied

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://developer.android.com/develop/ui/compose/designsystems/material3
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ライト/ダークは isSystemInDarkTheme() で切り替え、dynamic color は壁紙由来の配色。Compose の実装の入口として使える。

### S21 material-components-android（Typography theming、M3 の型スケール）

> `textAppearanceDisplayLarge` | Regular 57sp `textAppearanceDisplayMedium` | Regular 45sp `textAppearanceDisplaySmall` | Regular 36sp `textAppearanceHeadlineLarge` | Regular 32sp `textAppearanceHeadlineMedium` | Regular 28sp `textAppearanceHeadlineSmall` | Regular 24sp

> `textAppearanceTitleLarge` | Regular 22sp `textAppearanceTitleMedium` | Medium 16sp `textAppearanceTitleSmall` | Medium 14sp `textAppearanceBodyLarge` | Regular 16sp `textAppearanceBodyMedium` | Regular 14sp `textAppearanceBodySmall` | Regular 12sp `textAppearanceLabelLarge` | Medium 14sp `textAppearanceLabelMedium` | Medium 12sp `textAppearanceLabelSmall` | Medium 11sp

- 媒体・日付: 2026-11-15 取得時点（master ブランチ）
- URL: https://raw.githubusercontent.com/material-components/material-components-android/master/docs/theming/Typography.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: M3 baseline の型スケール（Display 57/45/36sp、Headline 32/28/24sp、Title 22/16/14sp、Body 16/14/12sp、Label 14/12/11sp）。Markdown の生ファイル。ライセンス: ファイル内に表示なし。リポジトリ直下の LICENSE は Apache License 2.0（ファイル単体への適用は未確認）。

### S22 material-components-android（Shape theming、M3 の角丸スケール）

> ShapeAppearance.Material3.Corner.None` | No corners (i.e., fully rectangular) | 0dp `ShapeAppearance.Material3.Corner.ExtraSmall` | Shape with extra small corner size | 4dp `ShapeAppearance.Material3.Corner.Small` | Shape with small corner size | 8dp `ShapeAppearance.Material3.Corner.Medium` | Shape with medium corner size | 12dp `ShapeAppearance.Material3.Corner.Large` | Shape with large corner size | 16dp

> ShapeAppearance.Material3.Corner.LargeIncreased` | Shape with increased large corner size | 20dp

> ShapeAppearance.Material3.Corner.ExtraLarge` | Shape with extra large corner size | 28dp

> ShapeAppearance.Material3.Corner.ExtraLargeIncreased` | Shape with increased extra large corner size | 32dp

> ShapeAppearance.Material3.Corner.ExtraExtraLarge` | Shape with extra extra large corner size | 48dp

> ShapeAppearance.Material3.Corner.Full` | Shape with full corner size </br> i.e., circle with rounded corners or rhombus with cut corners | 50%

- 媒体・日付: 2026-11-15 取得時点（master ブランチ）
- URL: https://raw.githubusercontent.com/material-components/material-components-android/master/docs/theming/Shape.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: M3 の角丸スケール（None 0dp・ExtraSmall 4dp・Small 8dp・Medium 12dp・Large 16dp・ExtraLarge 28dp など）。Markdown の生ファイル。ライセンス: ファイル内に表示なし。リポジトリ直下の LICENSE は Apache License 2.0（ファイル単体への適用は未確認）。

### S23 material-web（Theming、トークンの階層）

> Each component token maps to a system token, which has a concrete reference value.

> Reference tokens hold concrete values, such as a hex color, pixel size, or font family name.

> System tokens define decisions and roles that give the design system its character, from color and typography, to elevation and shape.

- 媒体・日付: 2026-11-15 取得時点（main ブランチ。文書の鮮度表示は 2026-07-31）
- URL: https://raw.githubusercontent.com/material-components/material-web/main/docs/theming/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Material の公式トークンの 3 階層（reference → system → component）。Web では CSS カスタムプロパティ。デザイントークン設計の最も直接的な一次出典の 1 つ。Markdown の生ファイル。

### S24 material-web（Theming 冒頭）

> creates unique branded products with familiar patterns and accessible interactions.

- 媒体・日付: 2026-11-15 取得時点
- URL: https://raw.githubusercontent.com/material-components/material-web/main/docs/theming/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: テーミングの目的を「馴染みのあるパターンとアクセシブルな操作で、固有のブランド製品をつくる」と述べる。画一化への Google 側の公式の立場。Markdown の生ファイル。

### S25 material-web（Color、トークン命名）

> Tokens follow the naming convention `--md-sys-color-<token>`.

- 媒体・日付: 2026-11-15 取得時点
- URL: https://raw.githubusercontent.com/material-components/material-web/main/docs/theming/color.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: システムトークンの命名規則（--md-sys-color-*）。Markdown の生ファイル。

### S26 material-web（README）

> MWC is in maintenance mode pending new maintainers

- 媒体・日付: 2026-11-15 取得時点
- URL: https://raw.githubusercontent.com/material-components/material-web/main/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Web Components 版の Material が保守モードである現況。新規採用の判断に直結する。Markdown の生ファイル。

### S27 material-web メンテナ（asyncliz）「MWC is in maintenance mode」告知

> Material Design is focusing on support for Google's large-scale internal Wiz framework, and has reassigned the engineers working on Material Web Components. This places MWC into maintenance mode.

> MWC is not deprecated or going away, but Material Design is no longer actively staffing its development.

> New features and components are no longer planned.

- 媒体・日付: 2024-06-10
- URL: https://github.com/material-components/material-web/discussions/5642
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Material 公式の Web 実装の保守モード移行の告知（メンテナ本人の投稿）。理由は社内フレームワーク Wiz への注力と人員の再配置。

### S28 material-components-android（README、Views 版の maintenance mode）

> This means that the Views-based Material Components for Android library (MDC-Android) is now in maintenance mode.

- 媒体・日付: 2026-11-15 取得時点の README（日付表示なし）
- URL: https://raw.githubusercontent.com/material-components/material-components-android/master/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Views 版 Material Components は保守モード、Compose への移行を促す。Android 新規開発の前提を変える現況。Markdown の生ファイル。

### S29 Nick Butcher（Android Developers Blog「Android UI Development is Compose First」）

> we believe that all Android UI should be built with Compose; we call this going Compose First.

> We now consider the View components that Compose replaces (components in the android.widget package) to be in maintenance mode

> We have no plans to deprecate or remove View components and will continue to support them with critical bug fixes, but they will receive no new features.

- 媒体・日付: 2026-05-19
- URL: https://android-developers.googleblog.com/2026/05/android-ui-development-is-compose-first.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Android の UI は Compose First。Views のコンポーネントは保守モードで、新機能は入らないが廃止の予定もない（3 番目の引用）。

### S30 Android Developers「Use window size classes」

> Compact width width < 600dp 99.96% of phones in portrait Medium width 600dp ≤ width < 840dp 93.73% of tablets in portrait, most large unfolded inner displays in portrait Expanded width 840dp ≤ width < 1200dp 97.22% of tablets in landscape, most large unfolded inner displays in landscape are at least expanded width Large width 1200dp ≤ width < 1600dp Large tablet displays Extra-large width width ≥ 1600dp Desktop displays

> Compact height height < 480dp 99.78% of phones in landscape Medium height 480dp ≤ height < 900dp 96.56% of tablets in landscape, 97.59% of phones in portrait Expanded height height ≥ 900dp

> Compute the current WindowSizeClass using the currentWindowAdaptiveInfo() top‑level function of the androidx.compose.material3.adaptive library.

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes
- 取得日: 2026-11-15
- 検証区分: A
- 備考: window size class の境界値（幅: 600・840・1200・1600dp、高さ: 480・900dp）。表中の「phones in portrait の 99.96%」などは Google の集計で、母集団は原文に明示されていない。3 番目の引用は、Compose で現在の WindowSizeClass を得る入口（currentWindowAdaptiveInfo）。同ページの高さの例は isHeightAtLeastBreakpoint と HEIGHT_DP_MEDIUM_LOWER_BOUND を使う（コード片で、引用にしていない）。幅の判定に使う関数・定数の名は同ページに例が無く、未照合。

### S31 Android Developers「Make apps more accessible」

> we recommend that each interactive UI element have a focusable area, or touch target size, of at least 48dpx48dp.

> Note: For precise input (mouses and trackpads), the touch target can be smaller.

> In Jetpack Compose, many built-in Material components like Button, IconButton, and ListItem already enforce this minimum size.

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://developer.android.com/guide/topics/ui/accessibility/apps
- 取得日: 2026-11-15
- 検証区分: A
- 備考: タッチターゲットは 48dp × 48dp 以上を推奨。ポインタ（マウス・トラックパッド）入力なら小さくてよい（2 番目の引用）。Compose の Material コンポーネント（Button・IconButton・ListItem）は既定でこの最小サイズを確保し、独自の操作要素は自分で設定する（3 番目の引用）。

### S32 Android Developers「Implement dark theme」（Views）

> Force Dark analyzes each view of your light-themed app and applies a dark theme automatically before it is drawn to the screen.

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://developer.android.com/develop/ui/views/theming/darktheme
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Force Dark（Android 10、Views 向け）は自動変換。本格的なダークテーマの代わりに近道として使えるが、設計されたダークテーマではない。

### S33 Android Developers「Canonical layouts」

> Canonical layouts are proven, versatile layouts that provide an optimal user experience on a variety of form factors. The canonical layouts support small screen phones as well as tablets, foldables, and ChromeOS devices. Derived from Material Design guidance

> The list-detail layout enables users to explore lists of items that have descriptive, explanatory, or other supplementary information—the item detail.

> A feed layout arranges equivalent content elements in a configurable grid for quick, convenient viewing of a large amount of content.

> Supporting pane layout organizes app content into primary and secondary display areas.

> determines whether to show the list and detail panes at the same time (when the width window size class is expanded) or just the list or detail pane (when the width window size class is medium or compact)

> When showing just the detail pane on small window sizes, add a BackHandler to remove the detail pane and display just the list pane.

> ListDetailPaneScaffold is a high-level composable that simplifies the implementation of list-detail layouts.

> To ensure unidirectional data flow, hoist all state, including current window size class and detail of the selected list item (if any), so all composables have access to the data and can render correctly.

> A list‑detail layout responds accordingly, preserving app state:

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 正準レイアウトは Material Design の指針に由来する検証済みのレイアウトで、list-detail・supporting pane・feed の 3 つ（2〜4 番目の引用に各定義）。list-detail は ListDetailPaneScaffold で実装する、と同ページが書く（7 番目の引用に関数名がある）。5 番目の引用は、幅が expanded のとき一覧と詳細を同時に、medium か compact のとき片方だけを見せるという切り替えの条件。6 番目の引用は、狭い窓で詳細だけを見せているとき、BackHandler で一覧へ戻すこと。8 番目の引用は、窓の大きさと選択した項目の状態を持ち上げる（hoist）こと。9 番目の引用は、窓の大きさの区分が変わっても list-detail がアプリの状態を保つこと（引用の直後に、狭まったときの詳細の扱いなどが続く）。同ページの最小実装は rememberListDetailPaneScaffoldNavigator と ExperimentalMaterial3AdaptiveApi の OptIn を使う（コード片で、引用にしていない。版で変わりうる）。
