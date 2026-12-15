# designer-accessibility 出典台帳: デザインシステムと画面の型ごとの指針

`sources.md` から主題別に分けた出典台帳の一部（S146〜S176 の 31 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## デザインシステムと画面の型ごとの指針

### S146 GOV.UK Design System（Accessibility）

> Using the GOV.UK Design System in a service does not immediately make that service accessible.

- 媒体・日付: GitHub alphagov/govuk-design-system, commit 5f31aa7e
- URL: https://design-system.service.gov.uk/accessibility/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/accessibility/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。部品を使えば済むという誤解への注意。原稿は alphagov/govuk-design-system（コードは MIT）。公開サイトの本文は Open Government Licence v3.0（公開ページ末尾で確認）

### S147 GOV.UK Design System（Error message）

> To help screen reader users, the error message component includes a hidden 'Error:' before the error message.

- 媒体・日付: GitHub alphagov/govuk-design-system, commit 5f31aa7e
- URL: https://design-system.service.gov.uk/components/error-message/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/error-message/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。同ページは入力を消さないこと、please・sorry・valid／invalid・oops を使わないことも挙げる

### S148 GOV.UK Design System（Error summary）

> Always show an error summary when there is a validation error, even if there’s only one.

- 媒体・日付: GitHub alphagov/govuk-design-system, commit 5f31aa7e
- URL: https://design-system.service.gov.uk/components/error-summary/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/error-summary/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。同ページは送信後にフォーカスをエラーの要約へ移すことも求める

### S149 GOV.UK Design System（Validation）

> Do not validate when the user moves away from a field.

- 媒体・日付: GitHub alphagov/govuk-design-system, commit 5f31aa7e
- URL: https://design-system.service.gov.uk/patterns/validation/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/patterns/validation/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。入力欄を離れた時点で検証しない。同ページは入力の遅い利用者への影響、音声入力（特に数字）で入る余分な文字を無視することも挙げる

### S150 GOV.UK Design System（Table）

> A caption helps users find, navigate and understand tables.

- 媒体・日付: GitHub alphagov/govuk-design-system, commit 5f31aa7e
- URL: https://design-system.service.gov.uk/components/table/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/table/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。同ページはレイアウトに表を使わないこと、表のデータを減らすことも挙げる

### S151 GOV.UK Design System（Passwords）

> let users paste their password

- 媒体・日付: GitHub alphagov/govuk-design-system, commit 5f31aa7e
- URL: https://design-system.service.gov.uk/patterns/passwords/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/patterns/passwords/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。同ページは最低 8 文字・最大長を設けない・試行回数は 5〜10 回を挙げる（出典あり）

### S152 USWDS（Modal: When to consider something else）

> Before using a modal, consider whether there’s another component that might be less disruptive for the user. Modals should be a last resort.

- 媒体・日付: GitHub uswds/uswds-site, commit af13d80f
- URL: https://designsystem.digital.gov/components/modal/
- URL（原稿）: https://raw.githubusercontent.com/uswds/uswds-site/af13d80f071c3d897bee422f51954d9d7d156474/_components/modal/guidance/when-to-consider-something-else.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。原稿は uswds/uswds-site（LICENSE.md: 米国政府の著作物として public domain、CC0 1.0 で放棄）

### S153 USWDS（Modal: Accessibility）

> placing the close button at the bottom of the modal will prevent some screen readers from reading the close button first

- 媒体・日付: GitHub uswds/uswds-site, commit af13d80f
- URL: https://designsystem.digital.gov/components/modal/
- URL（原稿）: https://raw.githubusercontent.com/uswds/uswds-site/af13d80f071c3d897bee422f51954d9d7d156474/_components/modal/guidance/accessibility.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。閉じるボタンの位置と読み上げ順。キーボードで背面へフォーカスが移らないことを確かめるとも記載

### S154 USWDS（Table: Accessibility）

> Scrollable tables need to be focusable.
>
> Add an `aria-live` region to the page when enabling row sorting.
>
> automatically announces when the sort state changes for visitors using screen readers, but it must be added to the HTML document before load

- 媒体・日付: GitHub uswds/uswds-site, commit af13d80f
- URL: https://designsystem.digital.gov/components/table/
- URL（原稿）: https://raw.githubusercontent.com/uswds/uswds-site/af13d80f071c3d897bee422f51954d9d7d156474/_components/table/guidance/accessibility.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。横スクロールする表に tabindex=0 を付ける。見出しは 2 行まで、並べ替えはライブリージョンで伝えるとも記載

### S155 USWDS（Alert: Accessibility）

> Users should be able to understand the purpose of the alert without relying solely on its color or the shape of its icon.

- 媒体・日付: GitHub uswds/uswds-site, commit af13d80f
- URL: https://designsystem.digital.gov/components/alert/
- URL（原稿）: https://raw.githubusercontent.com/uswds/uswds-site/af13d80f071c3d897bee422f51954d9d7d156474/_components/alert/guidance/accessibility.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。エラー・緊急は role=alert、成功は role=status、情報は role=region と使い分ける記載あり。デジタル庁（S166）は入力エラーのリアルタイム通知を禁じており、対象が違う

### S156 USWDS（Sign-in form template: Accessibility）

> Don’t automatically sign out a user without giving them 20 seconds' advance notice to request more time.

- 媒体・日付: GitHub uswds/uswds-site, commit af13d80f
- URL: https://designsystem.digital.gov/templates/form-templates/sign-in-form/
- URL（原稿）: https://raw.githubusercontent.com/uswds/uswds-site/af13d80f071c3d897bee422f51954d9d7d156474/_templates/form-templates/sign-in/guidance/accessibility.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。自動サインアウト前の予告（出典あり: 20 秒）

### S157 USWDS（Data visualizations）

> Your audience shouldn't be required to interact with a visualization to understand its message.

- 媒体・日付: GitHub uswds/uswds-site, commit af13d80f
- URL: https://designsystem.digital.gov/components/data-visualizations/
- URL（原稿）: https://raw.githubusercontent.com/uswds/uswds-site/af13d80f071c3d897bee422f51954d9d7d156474/_components/data-visualizations/data-visualizations.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。図の要点を操作なしで伝える。スクリーンリーダーで読める表を添えるとも記載（原文に an screen-reader の誤記）

### S158 Carbon Design System（Modal: Accessibility）

> For destructive interactions, the “cancel” button takes focus, not the red danger/delete button.

- 媒体・日付: GitHub carbon-design-system/carbon-website, commit 5e9cd1da
- URL: https://carbondesignsystem.com/components/modal/accessibility/
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/modal/accessibility.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。破壊的な操作の確認での初期フォーカス。入力を伴うダイアログでは最初の入力欄にフォーカスすることを注釈で指示するとも記載。原稿は carbon-design-system/carbon-website（Apache-2.0）。リポジトリは archived（最終 push 2026-09-30）。公開ページは引き続き配信中

### S159 Carbon Design System（Notification: Accessibility）

> Inline and toast notifications do not contain interactive elements, and they do not receive focus.

- 媒体・日付: GitHub carbon-design-system/carbon-website, commit 5e9cd1da
- URL: https://carbondesignsystem.com/components/notification/accessibility/
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/notification/accessibility.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。操作を含む通知は別扱い（alertdialog でフォーカスを閉じ込める）と同ページにある

### S160 Carbon Design System（Data table: Accessibility）

> Since there is no persistent visual indicator that a table is sortable, designers need to annotate if a table should be implemented with sortable column headers.

- 媒体・日付: GitHub carbon-design-system/carbon-website, commit 5e9cd1da
- URL: https://carbondesignsystem.com/components/data-table/accessibility/
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/data-table/accessibility.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。見た目に出ない仕様を注釈で渡す例

### S161 Carbon Design System（Tabs: Accessibility）

> Tabs take at least two tabstops, one for the tablist and one for the tabpanel.

- 媒体・日付: GitHub carbon-design-system/carbon-website, commit 5e9cd1da
- URL: https://carbondesignsystem.com/components/tabs/accessibility/
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/tabs/accessibility.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。タブのキーボード操作の前提

### S162 Material Web（Dialog docs）

> Focus trapping is recommended for accessibility, and should not typically be disabled.

- 媒体・日付: GitHub material-components/material-web, commit 37aa14b8
- URL: https://material-web.dev/components/dialog/
- URL（原稿）: https://raw.githubusercontent.com/material-components/material-web/37aa14b843dcaeb3a46f898679fa6fcd109b1905/docs/components/dialog.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。noFocusTrap 属性の説明。material-web は README で maintenance mode と表示（取得日時点）。m3.material.io は JS 描画で本文を取得できなかった。リポジトリは Apache-2.0

### S163 デジタル庁デザインシステム（アクセシビリティ）

> デザインシステムによって達成できるアクセシビリティは、考慮すべきアクセシビリティ全体の一部であることに留意してください。

- 媒体・日付: design.digital.go.jp/dads, 2025-10-29 更新
- URL: https://design.digital.go.jp/dads/guidance/accessibility/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同ページの法制度の記述は、この台帳の対象外。デジタル庁デザインシステム（β）。デジタル庁のコンテンツは公共データ利用規約（PDL1.0）で出典の記載が必要（https://www.digital.go.jp/copyright-policy で確認）。公式の Markdown 版（https://design.digital.go.jp/dads/dads-markdown-20261021.zip 、2026-10-21 版。リソースのページで配布）の同じ文書にも照合文字列があることを確かめた。zip のため公開ページで照合する

### S164 デジタル庁デザインシステム（モーダルダイアログ）

> 削除などの破壊的な操作では、確認ダイアログを表示しても、利用者が内容を確認せずに操作を進めると安全対策として機能しません。

- 媒体・日付: design.digital.go.jp/dads, 2026-09-09 更新
- URL: https://design.digital.go.jp/dads/components/modal-dialog/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見出し「確認ダイアログだけを安全対策にしない」の下の本文。誤って削除しない設計や取り消し・復元できる設計を検討するよう続く。同ページはフォームをモーダルに入れない、操作なしに表示しない、アクションボタンがあるときは閉じるボタンを置かないことも挙げる。公式の Markdown 版（https://design.digital.go.jp/dads/dads-markdown-20261021.zip 、2026-10-21 版。リソースのページで配布）の同じ文書にも照合文字列があることを確かめた。zip のため公開ページで照合する

### S165 デジタル庁デザインシステム（インプットテキストのアクセシビリティ）

> 原則としてプレースホルダーテキストを使用しないでください。

- 媒体・日付: design.digital.go.jp/dads, 2025-08-20 更新
- URL: https://design.digital.go.jp/dads/components/input-text/accessibility/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同ページは maxlength を使わない（かな入力の例）、コピー＆ペーストを無効にしないことも挙げる。公式の Markdown 版（https://design.digital.go.jp/dads/dads-markdown-20261021.zip 、2026-10-21 版。リソースのページで配布）の同じ文書にも照合文字列があることを確かめた。zip のため公開ページで照合する

### S166 デジタル庁デザインシステム（インプットテキストのアクセシビリティ）

> エラーテキストを、aria-live属性を用いてリアルタイムにスクリーンリーダーに通知してはいけません。

- 媒体・日付: design.digital.go.jp/dads, 2025-08-20 更新
- URL: https://design.digital.go.jp/dads/components/input-text/accessibility/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 入力中のエラーを逐一読み上げさせない。USWDS の role=alert（S155）はページ単位の通知で、対象が違う。公式の Markdown 版（https://design.digital.go.jp/dads/dads-markdown-20261021.zip 、2026-10-21 版。リソースのページで配布）の同じ文書にも照合文字列があることを確かめた。zip のため公開ページで照合する

### S167 デジタル庁デザインシステム（テーブルのアクセシビリティ）

> スクリーンリーダーは内容を線形に把握するという仕様上、セルとセル見出しの相互参照が多くなるような構造の場合に、閲覧が大変難しくなります。

- 媒体・日付: design.digital.go.jp/dads, 2026-10-14 更新
- URL: https://design.digital.go.jp/dads/components/table/accessibility/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 複雑な表を分ける理由。W3C の表の tips（S171）と一致。公式の Markdown 版（https://design.digital.go.jp/dads/dads-markdown-20261021.zip 、2026-10-21 版。リソースのページで配布）の同じ文書にも照合文字列があることを確かめた。zip のため公開ページで照合する

### S168 デジタル庁デザインシステム（ウェブアクセシビリティ方針）

> コンテンツ単位でのJIS試験通過をリリース判定の条件とし、AAに準拠できていない状態ではコンテンツを公開しません。

- 媒体・日付: design.digital.go.jp/dads, 2025-12-10 更新
- URL: https://design.digital.go.jp/dads/webaccessibility/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開前の試験を公開判定の条件にする運用の例。適合の表記・法的な位置づけは、この台帳の対象外。デジタル庁デザインシステム（β）。デジタル庁のコンテンツは公共データ利用規約（PDL1.0）で出典の記載が必要（https://www.digital.go.jp/copyright-policy で確認）。公式の Markdown 版（https://design.digital.go.jp/dads/dads-markdown-20261021.zip 、2026-10-21 版。リソースのページで配布）の同じ文書にも照合文字列があることを確かめた。zip のため公開ページで照合する

### S169 W3C WAI（Forms Tutorial, Form Instructions）

> While placeholder text provides valuable guidance for many users, placeholder text is not a replacement for labels.

- 媒体・日付: w3.org/WAI/tutorials, Updated 13 May 2024
- URL: https://www.w3.org/WAI/tutorials/forms/instructions/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S170 W3C WAI（Forms Tutorial, User Notifications）

> error messages should be easy to understand and should provide simple instructions on how they can be resolved.

- 媒体・日付: w3.org/WAI/tutorials, Updated 03 June 2022
- URL: https://www.w3.org/WAI/tutorials/forms/notifications/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 送信後の全体の通知（見出し・ページタイトル・エラーの一覧）と入力欄ごとの通知を組み合わせる

### S171 W3C WAI（Tables Tutorial, Tips and Tricks）

> It’s usually better to break up complex tables into simple individual tables, each containing the data for one sub-topic.

- 媒体・日付: w3.org/WAI/tutorials, Updated 13 May 2024
- URL: https://www.w3.org/WAI/tutorials/tables/tips/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 複雑な表を分ける。狭い画面・拡大時に表の形が変わっても構造を保つことも同ページにある

### S172 W3C WAI（Images Tutorial, Complex Images）

> In these cases, a two-part text alternative is required.
>
> The first part is the short description to identify the image and, where appropriate, indicate the location of the long description.
>
> The second part is the long description – a textual representation of the essential information conveyed by the image.

- 媒体・日付: w3.org/WAI/tutorials, Updated 08 April 2026
- URL: https://www.w3.org/WAI/tutorials/images/complex/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: グラフ・図・地図は短い説明と長い説明の 2 段で代替する

### S173 W3C WAI（Captions/Subtitles）

> Captions are a text version of the speech and non-speech audio information needed to understand the content.
>
> They are displayed within the media player and are synchronized with the audio.
>
> Most are “closed captions” that can be hidden or shown by people watching the video.

- 媒体・日付: w3.org/WAI/media/av, Updated 17 September 2024
- URL: https://www.w3.org/WAI/media/av/captions/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 話し声以外の音も含める

### S174 W3C WAI（Description of Visual Information）

> Description explains visual information needed to understand the content.
>
> integrated description — description is included in the main speakers’ scripts
>
> alternative video — description is included in a separate video
>
> separate file — description is in a timed text file or synched audio file; must be supported by the media player
>
> description is naturally woven into the script for the main speaker(s)
>
> usually best for most training videos, yet not most stories

- 媒体・日付: w3.org/WAI/media/av, Updated 17 September 2024
- URL: https://www.w3.org/WAI/media/av/description/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 音声解説の作り方（台本に織り込む・別の動画・別ファイル）を比べる

### S175 W3C WAI（Designing for Web Accessibility）

> Provide a place in your design for alternatives for images and media.

- 媒体・日付: w3.org/WAI/tips/designing, Updated 16 July 2024
- URL: https://www.w3.org/WAI/tips/designing/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 書き起こしへのリンク・音声解説版・アイコンに添える文字・表や複雑な図の説明の置き場所を、見た目の設計の段階で用意する

### S176 Chartability（Frank Elavsky ほか）

> Chartability is a set of heuristics (testable questions) for ensuring that data visualizations, systems, and interfaces are accessible.

- 媒体・日付: chartability.fizz.studio（日付表示なし。関連論文 EuroVis 2022）
- URL: https://chartability.fizz.studio/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 図の評価の観点集。ライセンスは同ページで未確認。短い引用に留める
