# designer-ux-writing 出典台帳: 部品ごとの文言（1）

`sources.md` から主題別に分けた出典台帳の一部（S030〜S058 の 29 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 部品ごとの文言（ボタン・エラー・空・確認・通知・ヘルプ・メール）

### S030 Mailchimp Content Style Guide（Web Elements）

> Button copy should always include verbs. Keep things clear and concise, and use sentence case.

- 媒体・日付: Mailchimp Content Style Guide「Web elements」／照合に使った commit c369d82（2022-05-04）
- URL: https://styleguide.mailchimp.com/web-elements/
- URL（原稿）: https://raw.githubusercontent.com/mailchimp/content-style-guide/c369d8287c21446e86c35dddac6fbd4fdb97b863/06-web-elements.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ボタン＝動詞・簡潔・sentence case。CC BY-NC 4.0（00-index.html.md に明記。「credit Mailchimp」を求める）。非営利条件のため、配布 skill 本文への逐語転載は著者判断。要旨での利用を推奨

### S031 Mailchimp Content Style Guide（Writing Email Newsletters）

> More than 50 percent of emails are read on a mobile device.

- 媒体・日付: Mailchimp Content Style Guide「Writing Email Newsletters」／照合に使った commit c369d82（2022-05-04）
- URL: https://styleguide.mailchimp.com/writing-email-newsletters/
- URL（原稿）: https://raw.githubusercontent.com/mailchimp/content-style-guide/c369d8287c21446e86c35dddac6fbd4fdb97b863/10-writing-email-newsletters.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値は原文にあるが、原文自体が根拠（調査名）を示していない。2022 年以前の時点の主張として扱い、「出典あり数値」には数えない。CC BY-NC 4.0（00-index.html.md に明記。「credit Mailchimp」を求める）。非営利条件のため、配布 skill 本文への逐語転載は著者判断。要旨での利用を推奨

### S032 GOV.UK Design System（Error message）

> Do not clear any form fields when showing the Error message component.

- 媒体・日付: GOV.UK Design System「Error message」／リポジトリ commit 5f31aa7（2026-11-11）
- URL: https://design-system.service.gov.uk/components/error-message/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/error-message/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: エラー時に入力を消さない。サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S033 GOV.UK Design System（Error message）

> ‘valid’ and ‘invalid’ because they do not add anything to the message

- 媒体・日付: GOV.UK Design System「Error message」／リポジトリ commit 5f31aa7（2026-11-11）
- URL: https://design-system.service.gov.uk/components/error-message/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/error-message/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: invalid を避ける根拠（情報を足さない）。Win32 は incorrect への置換を勧める（別出典）。サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S034 GOV.UK Design System（Error message）

> Error messages should directly include language from the question or fieldset label.

- 媒体・日付: GOV.UK Design System「Error message」／リポジトリ commit 5f31aa7（2026-11-11）
- URL: https://design-system.service.gov.uk/components/error-message/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/error-message/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ラベルの語をエラー文に再使用する。サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S035 GOV.UK Design System（Error message）

> Do not use error messages to tell a user that they are not eligible or do not have permission to do something.

- 媒体・日付: GOV.UK Design System「Error message」／リポジトリ commit 5f31aa7（2026-11-11）
- URL: https://design-system.service.gov.uk/components/error-message/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/error-message/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 資格・権限の問題はエラーメッセージの役割ではない（別ページで説明する）。部品の守備範囲の線引き。サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S036 GOV.UK Design System（Error message）

> includes a hidden 'Error:' before the error message

- 媒体・日付: GOV.UK Design System「Error message」／リポジトリ commit 5f31aa7（2026-11-11）
- URL: https://design-system.service.gov.uk/components/error-message/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/error-message/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: スクリーンリーダー向けに視覚的に隠した接頭辞を入れる。文言と支援技術の接点。サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S037 GOV.UK Design System（Button）

> Write button text in sentence case, describing the action it performs.

- 媒体・日付: GOV.UK Design System「Button」／commit 5f31aa7
- URL: https://design-system.service.gov.uk/components/button/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/button/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S038 GOV.UK Design System（Text input）

> Do not use placeholder text in place of a label, or for hints or examples, as:
> it vanishes when the user starts typing, which can cause problems for users with memory conditions or when reviewing answers
> not all screen readers read it out

- 媒体・日付: GOV.UK Design System「Text input」／commit 5f31aa7
- URL: https://design-system.service.gov.uk/components/text-input/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/text-input/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 理由として、入力で消える・読み上げない支援技術がある・コントラスト（WCAG 1.4.3）を挙げる。ヒントや例にも使わない点で Carbon と食い違う。サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S039 GOV.UK Design System（Notification banner）

> use a notification banner to tell the user about validation errors
> Do not: use a notification banner to tell the user about validation errors - use an Error message component and Error summary component instead

- 媒体・日付: GOV.UK Design System「Notification banner」／commit 5f31aa7
- URL: https://design-system.service.gov.uk/components/notification-banner/
- URL（原稿）: https://raw.githubusercontent.com/alphagov/govuk-design-system/5f31aa7e06a2d9324e6fd4289eeaf815c4a00d46/src/components/notification-banner/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「Do not:」の箇条の一項目。入力エラーは通知バナーでなくエラー要約とエラーメッセージで出す。サイト本文は OGL v3.0（design-system.service.gov.uk のフッターで確認）。リポジトリの LICENSE は MIT（コード）

### S040 GOV.UK Service Manual（Writing for user interfaces）

> do not say ‘You have entered the wrong password’. Say ‘Wrong password’.

- 媒体・日付: GOV.UK Service Manual「Writing for user interfaces」／Published 10 October 2017, Last updated 16 April 2018
- URL: https://www.gov.uk/service-manual/design/writing-for-user-interfaces
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 主語「you」で利用者を責める形を避け、事実だけを短く言う例。OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S041 GOV.UK Service Manual（Writing for user interfaces）

> Say ‘sorry’ if something serious has gone wrong

- 媒体・日付: GOV.UK Service Manual「Writing for user interfaces」／Published 10 October 2017, Last updated 16 April 2018
- URL: https://www.gov.uk/service-manual/design/writing-for-user-interfaces
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 謝罪は深刻な障害のときだけ。OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S042 GOV.UK Service Manual（Writing for user interfaces）

> There’s no need to say ‘sorry’ in validation error messages.

- 媒体・日付: GOV.UK Service Manual「Writing for user interfaces」／Published 10 October 2017, Last updated 16 April 2018
- URL: https://www.gov.uk/service-manual/design/writing-for-user-interfaces
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 入力検証のエラーでは謝らない。OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S043 GOV.UK Service Manual（Sending emails and text messages）

> Say only one important thing in each message.

- 媒体・日付: GOV.UK Service Manual「Sending emails and text messages」／Published 21 June 2017, Last updated 3 October 2017
- URL: https://www.gov.uk/service-manual/design/sending-emails-and-text-messages
- 取得日: 2026-11-16
- 検証区分: A
- 備考: OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S044 GOV.UK Service Manual（Sending emails and text messages）

> start emails with ‘Dear [firstname lastname]’ not ‘Hi’ (you don’t need to do either for texts)

- 媒体・日付: GOV.UK Service Manual「Sending emails and text messages」／Published 21 June 2017, Last updated 3 October 2017
- URL: https://www.gov.uk/service-manual/design/sending-emails-and-text-messages
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 行政サービスの宛名の型。カジュアルな商用メールの流儀と対照。OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S045 GOV.UK Service Manual（Sending emails and text messages）

> Never send subscription messages unless the user has explicitly asked for them

- 媒体・日付: GOV.UK Service Manual「Sending emails and text messages」／Published 21 June 2017, Last updated 3 October 2017
- URL: https://www.gov.uk/service-manual/design/sending-emails-and-text-messages
- 取得日: 2026-11-16
- 検証区分: A
- 備考: OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S046 GOV.UK Service Manual（Sending emails and text messages）

> only send links which point to the GOV.UK domain

- 媒体・日付: GOV.UK Service Manual「Sending emails and text messages」／Published 21 June 2017, Last updated 3 October 2017
- URL: https://www.gov.uk/service-manual/design/sending-emails-and-text-messages
- 取得日: 2026-11-16
- 検証区分: A
- 備考: フィッシング対策としてのリンク先の制限。文言の信頼性の論点。OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S047 Apple Human Interface Guidelines（Writing）

> For example, just saying “Send” often works better than “Let’s do it!”

- 媒体・日付: Apple HIG「Writing」（取得時点の JSON）
- URL: https://developer.apple.com/design/human-interface-guidelines/writing
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/writing.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 動作を名指すボタン文言。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S048 Apple Human Interface Guidelines（Writing）

> Provide clear next steps on any blank screens.

- 媒体・日付: Apple HIG「Writing」（取得時点の JSON）
- URL: https://developer.apple.com/design/human-interface-guidelines/writing
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/writing.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空の状態に次の一手を置く。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S049 Apple Human Interface Guidelines（Alerts）

> Avoid displaying alerts for common, undoable actions, even when they’re destructive.

- 媒体・日付: Apple HIG「Alerts」
- URL: https://developer.apple.com/design/human-interface-guidelines/alerts
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/alerts.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 取り消せる操作には確認を出さない。Win32 と一致。GitLab の「重大度が高いときは名前入力」とは観点が異なる。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S050 Apple Human Interface Guidelines（Alerts）

> Avoid writing a title that doesn’t convey useful information

- 媒体・日付: Apple HIG「Alerts」
- URL: https://developer.apple.com/design/human-interface-guidelines/alerts
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/alerts.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 続けて「Error」「Error 329347 occurred」のような題名を悪例に挙げる。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S051 Apple Human Interface Guidelines（Alerts）

> Avoid using OK as the default button title unless the alert is purely informational.

- 媒体・日付: Apple HIG「Alerts」
- URL: https://developer.apple.com/design/human-interface-guidelines/alerts
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/alerts.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Carbon の用語集（OK は他に適切なラベルが無いときだけ）と一致。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S052 Apple Human Interface Guidelines（Text fields）

> Because placeholder text disappears when people start typing, it can also be useful to include a separate label describing the field to remind people of its purpose.

- 媒体・日付: Apple HIG「Text fields」
- URL: https://developer.apple.com/design/human-interface-guidelines/text-fields
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/text-fields.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: プレースホルダーをヒントに使う前提で、別ラベルは「有用なこともある」。GOV.UK より緩い。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S053 Apple Human Interface Guidelines（Notifications）

> Avoid sending multiple notifications for the same thing, even if someone hasn’t responded.

- 媒体・日付: Apple HIG「Notifications」
- URL: https://developer.apple.com/design/human-interface-guidelines/notifications
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/notifications.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S054 Apple Human Interface Guidelines（Notifications）

> avoid including private information that could be visible to others

- 媒体・日付: Apple HIG「Notifications」
- URL: https://developer.apple.com/design/human-interface-guidelines/notifications
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/notifications.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ロック画面などで第三者に見える前提の文言設計。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S055 Windows Win32 UX Guidelines（Error messages）

> Good error messages aren't just a UI problem, they are a software design problem.

- 媒体・日付: Microsoft Learn「Error Messages」（Win32 UX Guide、updated_at 2025-07-24）
- URL: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 文言だけでなく設計の問題として扱う。Microsoft Learn 掲載。源泉リポジトリ MicrosoftDocs/win32 の LICENSE は CC BY 4.0（raw.githubusercontent で確認）。照合は Learn の頁で行い、源泉リポジトリに同文があるかは未照合

### S056 Windows Win32 UX Guidelines（Error messages）

> most error messages could be nominees for the Hall of Shame

- 媒体・日付: Microsoft Learn「Error Messages」（Win32 UX Guide、updated_at 2025-07-24）
- URL: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自社の過去のエラー文への自己批判。Microsoft Learn 掲載。源泉リポジトリ MicrosoftDocs/win32 の LICENSE は CC BY 4.0（raw.githubusercontent で確認）。照合は Learn の頁で行い、源泉リポジトリに同文があるかは未照合

### S057 Windows Win32 UX Guidelines（Error messages）

> Failed to (use unable to instead)

- 媒体・日付: Microsoft Learn「Error Messages」（Win32 UX Guide、updated_at 2025-07-24）
- URL: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-error
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 避ける語の一覧の一項目。同じ一覧に Error, failure（→ problem）、Illegal, invalid, bad（→ incorrect）、Abort, kill, terminate（→ stop）、Catastrophic, fatal（→ serious）。Microsoft Learn 掲載。源泉リポジトリ MicrosoftDocs/win32 の LICENSE は CC BY 4.0（raw.githubusercontent で確認）。照合は Learn の頁で行い、源泉リポジトリに同文があるかは未照合

### S058 Windows Win32 UX Guidelines（Confirmations）

> Users quickly discover when a program has unnecessary confirmations and their natural response is to dismiss them as quickly as possible, often without reading.

- 媒体・日付: Microsoft Learn「Confirmations」（Win32 UX Guide、updated_at 2025-07-24）
- URL: https://learn.microsoft.com/en-us/windows/win32/uxguide/mess-confirm
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 確認ダイアログの形骸化（慣れ）の指摘。Microsoft Learn 掲載。源泉リポジトリ MicrosoftDocs/win32 の LICENSE は CC BY 4.0（raw.githubusercontent で確認）。照合は Learn の頁で行い、源泉リポジトリに同文があるかは未照合
