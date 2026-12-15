# designer-ux-writing 出典台帳: 部品ごとの文言（2）

`sources.md` から主題別に分けた出典台帳の一部（S059〜S086 の 28 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 部品ごとの文言（ボタン・エラー・空・確認・通知・ヘルプ・メール）（続き）

### S059 Windows Win32 UX Guidelines（Confirmations）

> Is the user about to abandon a task? If so, don't confirm.

- 媒体・日付: Microsoft Learn「Confirmations」（Win32 UX Guide、updated_at 2025-07-24）
- URL: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-confirm
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 確認の代わりに「Prevent errors.」「Provide undo.」を挙げる。Microsoft Learn 掲載。源泉リポジトリ MicrosoftDocs/win32 の LICENSE は CC BY 4.0（raw.githubusercontent で確認）。照合は Learn の頁で行い、源泉リポジトリに同文があるかは未照合

### S060 Windows Win32 UX Guidelines（Notifications）

> notifications are displayed for a fixed duration of 9 seconds

- 媒体・日付: Microsoft Learn「Notifications」（Win32 UX Guide、updated_at 2025-03-11）
- URL: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-notif
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Windows Vista 以降の表示時間（出典あり数値・OS 固有）。Microsoft Learn 掲載。源泉リポジトリ MicrosoftDocs/win32 の LICENSE は CC BY 4.0（raw.githubusercontent で確認）。照合は Learn の頁で行い、源泉リポジトリに同文があるかは未照合

### S061 Google Technical Writing（Error messages course）

> Great error messages answer two questions as clearly and concisely as possible:

- 媒体・日付: Google「Technical Writing: Error messages」（Last updated 2025-03-31）
- URL: https://developers.google.com/tech-writing/error-messages
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 二つの問いは What went wrong? と How does the user fix that problem?。CC BY 4.0（ページ末尾「the content of this page is licensed under the Creative Commons Attribution 4.0 License」）。AI 生成の Page Summary 欄は引用対象から除外

### S062 Google Technical Writing（Error messages: General error handling rules）

> Failure is inevitable; failing to report failures is inexcusable.

- 媒体・日付: Google「Error messages: General error handling rules」（Last updated 2025-03-31）
- URL: https://developers.google.com/tech-writing/error-messages/error-handling
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 黙って失敗しない（Don't fail silently の節）。CC BY 4.0（ページ末尾「the content of this page is licensed under the Creative Commons Attribution 4.0 License」）。AI 生成の Page Summary 欄は引用対象から除外

### S063 Adobe Spectrum（Writing for errors）

> The best error message is no error happening at all.

- 媒体・日付: Adobe Spectrum「Writing for errors」
- URL: https://spectrum.adobe.com/page/writing-for-errors/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: エラー文の前に、エラーを起こさない設計。Adobe 著作物（サイト利用規約。再利用許諾の明記なし）。出典を明示した短い引用に限る

### S064 Adobe Spectrum（Writing for errors）

> Don’t blame the user, even if the error is their fault

- 媒体・日付: Adobe Spectrum「Writing for errors」
- URL: https://spectrum.adobe.com/page/writing-for-errors/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Adobe 著作物（サイト利用規約。再利用許諾の明記なし）。出典を明示した短い引用に限る

### S065 Adobe Spectrum（Writing for errors）

> Put error codes at the end of the message

- 媒体・日付: Adobe Spectrum「Writing for errors」
- URL: https://spectrum.adobe.com/page/writing-for-errors/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: エラーコードは問い合わせ用に末尾へ。Adobe 著作物（サイト利用規約。再利用許諾の明記なし）。出典を明示した短い引用に限る

### S066 Adobe Spectrum（Writing for onboarding）

> Try to keep tutorials and product tours under 10 steps.

- 媒体・日付: Adobe Spectrum「Writing for onboarding」
- URL: https://spectrum.adobe.com/page/writing-for-onboarding/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 10 ステップは指針上の目安（根拠となる調査は示されていない）。Adobe 著作物（サイト利用規約。再利用許諾の明記なし）。出典を明示した短い引用に限る

### S067 GitLab Pajamas Design System（Destructive actions）

> Require input confirmation of the deleted object's name when the action removes additional resources within.

- 媒体・日付: Pajamas「Destructive actions」
- URL: https://design.gitlab.com/patterns/destructive-actions
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/fb06f8934ea4fe3eb6bc29a13a9a6695a719176e/contents/patterns/destructive-actions.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 重大度（high / medium / low）で摩擦を変える。low は摩擦なしも可。MIT（design.gitlab.com リポジトリの LICENSE で確認）

### S068 GitLab Pajamas Design System（Toast）

> Avoid using actions in a toast.

- 媒体・日付: Pajamas「Toast」
- URL: https://design.gitlab.com/components/toast
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/fb06f8934ea4fe3eb6bc29a13a9a6695a719176e/contents/components/toast.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: トーストに操作を置かない。Material（スナックバーの取り消し）と食い違う。MIT（design.gitlab.com リポジトリの LICENSE で確認）

### S069 GitLab Pajamas Design System（Tooltip）

> Tooltips should not auto-dismiss as it would violate

- 媒体・日付: Pajamas「Tooltip」
- URL: https://design.gitlab.com/components/tooltip
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/fb06f8934ea4fe3eb6bc29a13a9a6695a719176e/contents/components/tooltip.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: MIT（design.gitlab.com リポジトリの LICENSE で確認）

### S070 GitLab Pajamas Design System（Empty states）

> Try to limit to 5 words

- 媒体・日付: Pajamas「Empty states」
- URL: https://design.gitlab.com/patterns/empty-states
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/fb06f8934ea4fe3eb6bc29a13a9a6695a719176e/contents/patterns/empty-states.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空の状態の見出しの長さの目安（根拠となる調査は示されていない）。MIT（design.gitlab.com リポジトリの LICENSE で確認）

### S071 GitLab Pajamas Design System（Notifications）

> Overburdening users with notifications is fatiguing and inhibits productivity, but also devalues the notification system as a whole.

- 媒体・日付: Pajamas「Notifications」
- URL: https://design.gitlab.com/patterns/notifications
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/fb06f8934ea4fe3eb6bc29a13a9a6695a719176e/contents/patterns/notifications.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 通知疲れ。MIT（design.gitlab.com リポジトリの LICENSE で確認）

### S072 IBM Carbon Design System（Text input）

> it should not be used as a replacement for a persistent label nor should it contain crucial information

- 媒体・日付: Carbon「Text input」usage（carbon-website commit 5e9cd1d、2026-09-30）
- URL: https://www.carbondesignsystem.com/building-blocks/core/components/text-input/guidelines
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/text-input/usage.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: プレースホルダーにヒント・例を入れることは許す立場。Apache-2.0（carbon-website リポジトリ）。リポジトリは archived（Web サイトは PayloadCMS へ移行）なので時点情報として扱う。文書 URL は旧 URL（carbondesignsystem.com/components/... など）の転送先として 2026-11-16 に確認した新 URL。新サイトの本文が同文かは未照合

### S073 IBM Carbon Design System（Modal）

> Both the title and the button should reflect the action that will occur.

- 媒体・日付: Carbon「Modal」usage（commit 5e9cd1d）
- URL: https://www.carbondesignsystem.com/building-blocks/core/components/modal/guidelines
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/modal/usage.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 続けて、破壊的・取り消せない操作は danger modal を使うと書く。Apache-2.0（carbon-website リポジトリ）。リポジトリは archived（Web サイトは PayloadCMS へ移行）なので時点情報として扱う。文書 URL は旧 URL（carbondesignsystem.com/components/... など）の転送先として 2026-11-16 に確認した新 URL。新サイトの本文が同文かは未照合

### S074 IBM Carbon Design System（Notification）

> User actions are mandatory for error messages.

- 媒体・日付: Carbon「Notification」usage（commit 5e9cd1d）
- URL: https://www.carbondesignsystem.com/building-blocks/core/components/notification/guidelines
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/notification/usage.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: IBM Style の「user action」（解決の手順）をエラーに必須とする。Apache-2.0（carbon-website リポジトリ）。リポジトリは archived（Web サイトは PayloadCMS へ移行）なので時点情報として扱う。文書 URL は旧 URL（carbondesignsystem.com/components/... など）の転送先として 2026-11-16 に確認した新 URL。新サイトの本文が同文かは未照合

### S075 IBM Carbon Design System（Tooltip）

> contextual, helpful, and nonessential

- 媒体・日付: Carbon「Tooltip」usage（commit 5e9cd1d）
- URL: https://www.carbondesignsystem.com/building-blocks/core/components/tooltip/guidelines
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/tooltip/usage.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ツールチップに必須情報を入れない。Apache-2.0（carbon-website リポジトリ）。リポジトリは archived（Web サイトは PayloadCMS へ移行）なので時点情報として扱う。文書 URL は旧 URL（carbondesignsystem.com/components/... など）の転送先として 2026-11-16 に確認した新 URL。新サイトの本文が同文かは未照合

### S076 IBM Carbon Design System（Empty states pattern）

> Where possible, write this as a positive statement.

- 媒体・日付: Carbon「Empty states」pattern（commit 5e9cd1d）
- URL: https://www.carbondesignsystem.com/building-blocks/core/patterns/empty-states
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/patterns/empty-states-pattern/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空の状態の見出しを否定形にしない。Apache-2.0（carbon-website リポジトリ）。リポジトリは archived（Web サイトは PayloadCMS へ移行）なので時点情報として扱う。文書 URL は旧 URL（carbondesignsystem.com/components/... など）の転送先として 2026-11-16 に確認した新 URL。新サイトの本文が同文かは未照合

### S077 Material Components for Android（Snackbar）

> Snackbars can also offer the ability to perform an action, such as undoing an action that was just taken, or retrying an action that had failed.

- 媒体・日付: material-components-android docs/components/Snackbar.md（commit 66b0eeb）
- URL: https://github.com/material-components/material-components-android/blob/66b0eeb53afeb6025ffbbd37734b08e5bce197ed/docs/components/Snackbar.md
- URL（原稿）: https://raw.githubusercontent.com/material-components/material-components-android/66b0eeb53afeb6025ffbbd37734b08e5bce197ed/docs/components/Snackbar.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: M3 本体（m3.material.io）は JS 描画で取得できず、実装ドキュメントで代替。文書 URL は GitHub 上の同ファイル。Apache-2.0（material-components-android の LICENSE で確認）。実装ドキュメントであり、Material の UX ライティング指針そのものではない

### S078 Apple Human Interface Guidelines（Buttons）

> Using title-style capitalization, consider starting the label with a verb to help convey the button’s action

- 媒体・日付: Apple HIG「Buttons」
- URL: https://developer.apple.com/design/human-interface-guidelines/buttons
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/buttons.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「title-style capitalization」は Apple Style Guide への参照リンク。Apple はボタンを title-style とする。Alerts の頁は、題名が完全な文なら sentence-style、断片なら title-style と書き分ける。Writing の頁は要素の種類ごとに一方を選んで一貫させるよう求める。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S079 デジタル庁 デザインシステム（DADS）「インプットテキスト」使い方

> サポートテキストを企図して、プレースホルダーテキストを使用してはなりません。

- 媒体・日付: デジタル庁 デザインシステム、ページの更新日 2025 年 8 月 20 日
- URL: https://design.digital.go.jp/dads/components/input-text/usage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: プレースホルダーを説明文の代わりにしない。入力条件は常に見えるサポートテキストに書く。design.digital.go.jp 自体のライセンス表示は見つからず（www.digital.go.jp は PDL1.0）。短い引用にとどめる。DADS には文言専用のページは見つからなかった（取得した範囲の限界）

### S080 デジタル庁 デザインシステム（DADS）「インプットテキスト」使い方

> 具体的なエラー内容および訂正方法を記述します。

- 媒体・日付: デジタル庁 デザインシステム、ページの更新日 2025 年 8 月 20 日（2025-08-20）
- URL: https://design.digital.go.jp/dads/components/input-text/usage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: エラーテキストに「内容」と「訂正方法」を書く。SmartHR（S228）の「原因・対処」と同じ要素

### S081 Jakob Nielsen（NN/g。10 Usability Heuristics の 9 番）

> Error messages should be expressed in plain language (no error codes), precisely indicate the problem, and constructively suggest a solution.

- 媒体・日付: NN/g "10 Usability Heuristics for User Interface Design"（表示日 1994-04-24。名称と説明は Kate Moran・Feifei Liu が更新と記事が書く）
- URL: https://www.nngroup.com/articles/ten-usability-heuristics/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: エラー文言の 3 条件（平易な言葉・問題の特定・解決の提案）の根拠。原則の 5 番は Error Prevention で、文言で直す前に誤りを起こさせない設計が先にある

### S082 Tim Neusesser・Evan Sunwall（NN/g）

> Don't use phrasing that blames users or implies they are doing something wrong, such as invalid, illegal, or incorrect
> Avoid humor since it can become stale if users encounter the error frequently.

- 媒体・日付: NN/g "Error-Message Guidelines", 2023-05-14
- URL: https://www.nngroup.com/articles/error-message-guidelines/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 責める語（invalid・illegal・incorrect）と、繰り返し見るエラーでの冗談を避ける根拠。「監視される語」の英語側の出典。日本語の「不正な」「無効な」に当てはめるのは本 skill の整理（推測）。HTML では語の部分が強調タグで区切られている

### S083 Kate Kaplan（NN/g）

> Premature error messages, aggressively styled fields, and unnecessarily disruptive system-status messages feel bad-mannered and increase cognitive load for users during otherwise simple tasks.

- 媒体・日付: NN/g "Hostile Patterns in Error Messages", 2022-10-30
- URL: https://www.nngroup.com/articles/hostile-error-messages/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 入力途中で出るエラー、過剰に強調した入力欄、不要に作業を止める状態表示を「敵対的」と呼ぶ。文言だけでなく、出すタイミングと見た目も文言の印象を決める、という根拠

### S084 Don Norman

> Does human error cause accidents? Yes, but we need to know what led to the error: in the majority of instances it is inappropriate design of equipment or procedures.

- 媒体・日付: jnd.org "Human Error? No, Bad Design"（LinkedIn の連載を転載）, 2014-04-13
- URL: https://jnd.org/human-error-no-bad-design/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「利用者の誤り」と書く前に設計を疑う、という責めない文言の背景になる考え方。ライセンスはページ表示で CC BY-NC 4.0（ページ下部の表示。記事単位の適用は確認していない）

### S085 Microsoft（Windows デスクトップアプリの UX ガイドライン "Error messages"）

> use phrasing that blames the user or implies user error.
> For example, it is better to say An unknown error occurred than something that is likely to be inaccurate.

- 媒体・日付: Microsoft Learn "Error Messages in Windows 7 - Win32 apps"（ページの title 表示。ms.date は 2022-01-11。本文は Windows 7 の時代の UX ガイドラインで、Windows Vista への言及を含む）
- URL: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 つめは "Don't use phrasing that blames the user or implies user error." の後半（HTML で "Don't" の直後にタグがあり、照合は後半で行った）。2 つめは、原因が本当に分からないときは不正確な推測より「不明なエラー」と正直に書くほうがよい、という指針で、「『エラーが発生しました』は常に悪い」という単純化への反証になる。ほかに「please」の使いどころ、責めないための受動態の使い方も書く。© Microsoft

### S086 Ben Shneiderman

> As much as possible, design the interface so that users cannot make serious errors
> identical terminology should be used in prompts, menus, and help screens

- 媒体・日付: cs.umd.edu "Eight Golden Rules of Interface Design"（『Designing the User Interface』第 6 版 2016 の 3.3.4 節の版。原型は 1985 年と本人が書く）
- URL: https://www.cs.umd.edu/users/ben/goldenrules.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 5 番 Prevent errors。1 番は、プロンプト・メニュー・ヘルプで同じ用語を使うこと（用語の一貫性）を含む。用語集の運用の古い根拠
