# designer-accessibility 出典台帳: WCAG と達成基準（2）

`sources.md` から主題別に分けた出典台帳の一部（S024〜S046 の 23 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## WCAG と達成基準（続き）

### S024 W3C WCAG 2.2（2.5.7 Dragging Movements, Level AA, 2.2 で追加）

> All functionality that uses a dragging movement for operation can be achieved by a single pointer without dragging, unless dragging is essential or the functionality is determined by the user agent and not modified by the author.
>
> Success Criterion 2.5.2 Pointer Cancellation
>
> Pointer Cancellation (Level A) For functionality that can be operated using a single pointer
>
> Success Criterion 2.5.3 Label in Name
>
> Label in Name (Level A) For user interface components with labels that include text or images of text
>
> Success Criterion 2.5.4 Motion Actuation
>
> Motion Actuation (Level A) Functionality that can be operated by device motion or user motion can also be operated by user interface components
>
> No Down-Event The down-event of the pointer is not used to execute any part of the function
>
> Abort or Undo Completion of the function is on the up-event, and a mechanism is available to abort the function before completion or to undo the function after completion
>
> the name contains the text that is presented visually
>
> Functionality that can be operated by device motion or user motion can also be operated by user interface components and responding to the motion can be disabled to prevent accidental actuation
>
> Success Criterion 2.5.5 Target Size (Enhanced)
>
> Target Size (Enhanced) (Level AAA) The size of the target for pointer inputs is at least 44 by 44 CSS pixels

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 並べ替え・スライダー・カンバンのドラッグに、ドラッグなしの代替（ボタン・選択）を用意する。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S025 W3C WCAG 2.2（2.5.8 Target Size (Minimum), Level AA, 2.2 で追加）

> The size of the target for pointer inputs is at least 24 by 24 CSS pixels, except when:
>
> Undersized targets (those less than 24 by 24 CSS pixels) are positioned so that if a 24 CSS pixel diameter circle is centered on the bounding box of each, the circles do not intersect another target or the circle for another undersized target;

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 24×24 CSS px、または間隔の例外。文中のリンク（Inline）等の例外あり。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S026 W3C WCAG 2.2（3.2.6 Consistent Help, Level A, 2.2 で追加）

> If a web page contains any of the following help mechanisms, and those mechanisms are repeated on multiple web pages within a set of web pages, they occur in the same order relative to other page content, unless a change is initiated by the user:
>
> Success Criterion 3.1.1 Language of Page
>
> Language of Page (Level A) The default human language of each web page can be programmatically determined
>
> Success Criterion 3.2.1 On Focus
>
> On Focus (Level A) When any user interface component receives focus, it does not initiate a change of context
>
> Success Criterion 3.2.2 On Input
>
> On Input (Level A) Changing the setting of any user interface component does not automatically cause a change of context unless the user has been advised of the behavior before using the component.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 問い合わせ・ヘルプへの導線を置くなら、ページ間で同じ相対位置に。ヘルプを置くこと自体は求めない。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S027 W3C WCAG 2.2（3.3.1 Error Identification と 3.3.2 Labels or Instructions, Level A）

> If an input error is automatically detected, the item that is in error is identified and the error is described to the user in text.
>
> Labels or instructions are provided when content requires user input.
>
> Success Criterion 3.3.3 Error Suggestion
>
> Error Suggestion (Level AA) If an input error is automatically detected and suggestions for correction are known, then the suggestions are provided to the user, unless it would jeopardize the security or purpose of the content.
>
> Success Criterion 3.3.4 Error Prevention (Legal, Financial, Data)
>
> Error Prevention (Legal, Financial, Data) (Level AA) For web pages that cause legal commitments or financial transactions for the user to occur
>
> that modify or delete user-controllable data in data storage systems, or that submit user test responses, at least one of the following is true
>
> Reversible Submissions are reversible.
>
> Checked Data entered by the user is checked for input errors and the user is provided an opportunity to correct them.
>
> Confirmed A mechanism is available for reviewing, confirming, and correcting information before finalizing the submission.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: エラーは項目を特定して文字で説明。入力にはラベルか説明。プレースホルダーだけのラベルの是非は、この文からは直接言えない（Understanding・Techniques で確認）。 3.3.3 の末尾に、安全や目的を損なう場合の例外がある（原文は 2026-11-16 に WCAG 2.2 本体で逐語を確かめた）。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S028 W3C WCAG 2.2（3.3.7 Redundant Entry, Level A, 2.2 で追加）

> Information previously entered by or provided to the user that is required to be entered again in the same process is either:
>
> available for the user to select.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同じ手続きで既に入力した情報は自動入力か選択肢で。例外は本質的な再入力・セキュリティ・情報が無効になった場合。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S029 W3C WCAG 2.2（3.3.8 Accessible Authentication (Minimum), Level AA, 2.2 で追加）

> A cognitive function test (such as remembering a password or solving a puzzle) is not required for any step in an authentication process unless that step provides at least one of the following:
>
> Examples of mechanisms that satisfy this criterion include: support for password entry by password managers to reduce memory need, and copy and paste to reduce the cognitive burden of re-typing.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ログインで記憶・パズルを必須にしない。パスワード管理ソフトと貼り付けを妨げない設計（貼り付け禁止の入力欄は要注意）。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S030 W3C WCAG 2.2（4.1.2 Name, Role, Value, Level A）

> For all user interface components (including but not limited to: form elements, links and components generated by scripts), the name and role can be programmatically determined; states, properties, and values that can be set by the user can be programmatically set; and notification of changes to these items is available to user agents, including assistive technologies.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自作部品（div のボタン等）に名前・役割・状態を。ARIA の話はここに接続する。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S031 W3C WCAG 2.2（4.1.3 Status Messages, Level AA）

> In content implemented using markup languages, status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05） ／ Web Content Accessibility Guidelines (WCAG) 2.2（W3C 勧告。取得版の冒頭日付は 2024-12-12）（SC 4.1.3、レベル AA。2.1 で追加）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: トースト・保存完了・検索件数の更新は、焦点を動かさずに読み上げられること（role=status 等）。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用 ／ 2.1 で加わったことは WCAG 2.1 の「New Features in WCAG 2.1」の一覧（https://www.w3.org/TR/WCAG21/ 、「4.1.3 Status Messages (AA)」）で確かめた。トースト・保存完了表示などの通知を、焦点を移さずに支援技術へ届ける基準。ライブ領域の既定値の比較（`library-defaults.md`）の根拠。

### S032 W3C WCAG 2.2（用語集 label の注）

> A label is presented to all users whereas the name may be hidden and only exposed by assistive technology. In many (but not all) cases the name and the label are the same.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見えるラベルと、支援技術に渡る名前（accessible name）の区別。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S033 W3C WAI, Understanding Techniques for WCAG Success Criteria

> Techniques are informative — that means they are not required. The basis for determining conformance to WCAG 2.2 are the success criteria from the WCAG 2.2 standard — not the techniques.
>
> W3C cautions against requiring W3C's sufficient techniques. The only thing that should be required is meeting the WCAG 2.2 success criteria.
>
> Failures are things that cause accessibility barriers and fail specific success criteria.

- 媒体・日付: W3C WAI, Understanding WCAG 2.2（Updated 04 October 2026）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/understanding-techniques
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Techniques（達成方法）は参考で必須ではない。十分な達成方法を調達要件にすることに W3C 自身が注意を促す。失敗例（Failures）は避ける例。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S034 W3C WAI, Understanding SC 4.1.1 Parsing (Obsolete and removed)

> Since WCAG 2.0 was published, the specifications (such as HTML) and browsers have improved their handling of parsing errors. It is also the case that assistive technology used to do their own parsing of markup, but now rely on the browser.
>
> Many issues that would have failed this criterion will fail Info and Relationships or Name, Role, Value.

- 媒体・日付: W3C WAI, Understanding WCAG 2.2
- URL: https://www.w3.org/WAI/WCAG22/Understanding/parsing
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 4.1.1 削除の理由と、ID 重複などの問題は 1.3.1・4.1.2 で引き続き問われること。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S035 W3C WAI, Understanding SC 2.5.8 Target Size (Minimum)

> after reviewing the average target size of various high-traffic sites – the Working Group settled on the smaller measure of 24 by 24 CSS pixels for the "(Minimum)" version of this criterion, while 2.5.5 Target Size (Enhanced) uses the larger 44 by 44 CSS pixel measure as its threshold size.

- 媒体・日付: W3C WAI, Understanding WCAG 2.2
- URL: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 24px は多くのサイトの実態を見た妥協の値で、44px（2.5.5、AAA）が上位。数値は出典あり。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S036 W3C WAI, Understanding SC 2.4.11 Focus Not Obscured (Minimum)

> Typical types of content that can overlap focused items are sticky footers, sticky headers, and non-modal dialogs.
>
> A notification implemented as sticky content, such as a cookie banner, will fail this success criterion if it entirely obscures a component receiving focus.

- 媒体・日付: W3C WAI, Understanding WCAG 2.2
- URL: https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 固定ヘッダー・フッター・非モーダルの通知（Cookie バナー）が典型。対処は scroll-padding 等（同ページ）。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S037 W3C WAI, Understanding SC 1.4.3 Contrast (Minimum)

> When comparing the computed contrast ratio to the Success Criterion ratio, the computed values should not be rounded (e.g., 4.499:1 would not meet the 4.5:1 threshold).
>
> 18 point text or 14 point bold text is judged to be large enough to require a lower contrast ratio.

- 媒体・日付: W3C WAI, Understanding WCAG 2.2
- URL: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 閾値は丸めない（4.499:1 は不合格）。数値は出典あり。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S038 W3C WAI, What's New in WCAG 2.2

> WCAG 2.2 provides 9 additional success criteria since WCAG 2.1.
>
> The 2.0 and 2.1 success criteria are essentially the same in 2.2, with one exception: 4.1.1 Parsing is obsolete and removed from WCAG 2.2.

- 媒体・日付: W3C WAI（Updated: 5 October 2023）
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 2.1→2.2 の差分: 追加 9 件（2.4.11・2.4.12・2.4.13・2.5.7・2.5.8・3.2.6・3.3.7・3.3.8・3.3.9）、削除 1 件（4.1.1）。うち AA 以下は 6 件（2.4.11・2.5.7・2.5.8・3.2.6・3.3.7・3.3.8）。件数・番号は WCAG 2.2 本体の目次と照合済み。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S039 W3C WAI, WCAG 2 Overview（版の関係）

> WCAG 2.0, WCAG 2.1, and WCAG 2.2 are all existing standards. WCAG 2.2 does not deprecate or supersede WCAG 2.1, and WCAG 2.1 does not deprecate or supersede WCAG 2.0. W3C encourages you to use the latest version of WCAG.

- 媒体・日付: W3C WAI（Updated: 17 September 2026）
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 旧版は廃止されない。制度が 2.0/2.1 を参照していても 2.2 に合わせれば後方互換。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S040 W3C WAI, WCAG 2 Overview（公開日）

> WCAG 2.0 was published on 11 December 2008. WCAG 2.1 was published on 5 June 2018
>
> WCAG 2.2 was published on 5 October 2023, and an update was published on 12 December 2024.

- 媒体・日付: W3C WAI（Updated: 17 September 2026） ／ W3C WAI「WCAG 2 Overview」
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 年号の根拠。2.1 は 2018-06-05 公開（同ページ）。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用 ／ 2.1 と 2.2 の TR ページ冒頭の日付は再発行日（2.1 は 2025-05-06、2.2 は 2024-12-12）であり、初版の勧告日はこのページで確かめる。同ページは 2.0・2.1・2.2 の更新（2023-09-21、2024-12-12、2025-05-06）にも触れる ／ 続けて「an update was published on 12 December 2024」とある。

### S041 W3C WAI, WCAG 2 Overview（ISO/IEC 40500 と EN 301 549）

> ISO/IEC 40500:2025 is exactly the same as the October 2023 version of WCAG 2.2. We expect the December 2024 version of WCAG 2.2 to be available as ISO/IEC 40500:2026 by late 2026.
>
> The 2026 version of EN 301 549 uses WCAG 2.2.

- 媒体・日付: W3C WAI（Updated: 17 September 2026）
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 時点情報（2026-09-17 時点の W3C の見通し）。ISO/IEC 40500:2025 は 2023 年 10 月版と同一で、2024 年 12 月の更新は未反映。JIS 改正の土台。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S042 W3C, W3C Accessibility Guidelines (WCAG) 3.0, Working Draft（文書の位置づけ）

> It includes all requirements that have reached the developing status.
>
> This is a draft document and may be updated, replaced, or obsoleted by other documents at any time. It is inappropriate to cite this document as other than a work in progress.

- 媒体・日付: W3C Working Draft 10 September 2026
- URL: https://www.w3.org/TR/wcag-3.0/ / https://www.w3.org/TR/2026/WD-wcag-3.0-20260910/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 時点情報。WCAG 3 は作業草案で規範ではない。要件・数値を設計の根拠にしない。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S043 W3C, WCAG 3.0 Working Draft（WCAG 2 との関係）

> Meeting WCAG 2 at AA level means you will be close to meeting WCAG 3, but there may be differences.

- 媒体・日付: W3C Working Draft 10 September 2026
- URL: https://www.w3.org/TR/wcag-3.0/ / https://www.w3.org/TR/2026/WD-wcag-3.0-20260910/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 時点情報。草案の自己説明であり、将来の適合を保証しない。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S044 W3C WAI, WCAG 3 Introduction

> W3C Accessibility Guidelines (WCAG) 3 is currently an incomplete draft that will change.
>
> The best way to prepare for WCAG 3 in the future, is to meet WCAG 2.2 success criteria now.
>
> WCAG 3 is not expected to be a completed W3C standard for a few more years. WCAG 3 will not supersede WCAG 2 and WCAG 2 will not be deprecated for several years after WCAG 3 is finalized.

- 媒体・日付: W3C WAI（Updated: 25 September 2026）
- URL: https://www.w3.org/WAI/standards-guidelines/wcag/wcag3-intro/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 時点情報。「WCAG 3 に備える」相談には、まず 2.2 を満たすと答える根拠。 ライセンス: W3C の permissive license（WAI ページ末尾の表記。Permission to Use による）。短い逐語引用

### S045 W3C（WCAG 2.2: AAA でも届かない）

> Note that even content that conforms at the highest level (AAA) will not be accessible to individuals with all types, degrees, or combinations of disability, particularly in the cognitive, language, and learning areas.

- 媒体・日付: Web Content Accessibility Guidelines (WCAG) 2.2（W3C 勧告。取得版の冒頭日付は 2024-12-12）（Conformance Levels の注記）
- URL: https://www.w3.org/TR/WCAG22/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 認知・言語・学習の領域が特に届きにくいと標準が明記している

### S046 W3C（WCAG 2.2: 達成基準 2.2.1 Timing Adjustable）

> Adjust The user is allowed to adjust the time limit before encountering it over a wide range that is at least ten times the length of the default setting
>
> Turn off The user is allowed to turn off the time limit before encountering it; or
>
> Extend The user is warned before time expires and given at least 20 seconds to extend the time limit with a simple action (for example, "press the space bar"), and the user is allowed to extend the time limit at least ten times; or
>
> Essential Exception The time limit is essential and extending it would invalidate the activity; or

- 媒体・日付: Web Content Accessibility Guidelines (WCAG) 2.2（W3C 勧告。取得版の冒頭日付は 2024-12-12）（SC 2.2.1、レベル A）
- URL: https://www.w3.org/TR/WCAG22/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 時間制限の解除・調整・延長などの選択肢を定める。トーストの自動消去がこの基準の「time limit」に当たるかどうかを WCAG 本文は直接述べていない。両者を結ぶのは本 skill の整理（推測）として扱う（`library-defaults.md`）
