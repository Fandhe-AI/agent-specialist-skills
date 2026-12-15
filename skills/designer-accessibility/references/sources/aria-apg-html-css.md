# designer-accessibility 出典台帳: ARIA・APG・名前の算出・HTML と CSS

`sources.md` から主題別に分けた出典台帳の一部（S047〜S077 の 31 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## ARIA・APG・名前の算出

### S047 W3C WAI-ARIA 1.2（ネイティブの意味の補助）

> WAI-ARIA is intended to be used as a supplement for native language semantics, not a replacement. When the host language provides a feature that provides equivalent accessibility to the WAI-ARIA feature, use the host language feature. WAI-ARIA should only be used in cases where the host language lacks the needed role, state, and property indicators.

- 媒体・日付: W3C, Accessible Rich Internet Applications (WAI-ARIA) 1.2, W3C Recommendation 06 June 2023
- URL: https://www.w3.org/TR/wai-aria-1.2/ / https://www.w3.org/TR/2023/REC-wai-aria-1.2-20230606/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ネイティブの HTML 要素で足りるなら ARIA を使わない、の規範文書側の根拠（Using ARIA の第 1 規則は廃止扱いの草案のため、こちらを優先して引く）。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S048 W3C WAI-ARIA 1.2（aria-hidden）

> Authors MAY, with caution, use aria-hidden to hide visibly rendered content from assistive technologies only if the act of hiding this content is intended to improve the experience for users of assistive technologies by removing redundant or extraneous content. Authors using aria-hidden to hide visible content from screen readers MUST ensure that identical or equivalent meaning and functionality is exposed to assistive technologies.

- 媒体・日付: W3C, Accessible Rich Internet Applications (WAI-ARIA) 1.2, W3C Recommendation 06 June 2023
- URL: https://www.w3.org/TR/wai-aria-1.2/ / https://www.w3.org/TR/2023/REC-wai-aria-1.2-20230606/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見えている内容を隠すのは冗長な内容を除く場合に限り、同等の意味と機能を別に渡す義務がある。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S049 W3C WAI-ARIA 1.2（Presentational Roles Conflict Resolution）

> If an element is focusable, or otherwise interactive, user agents MUST ignore the presentation role and expose the element with its implicit role, in order to ensure that the element is operable.

- 媒体・日付: W3C, Accessible Rich Internet Applications (WAI-ARIA) 1.2, W3C Recommendation 06 June 2023
- URL: https://www.w3.org/TR/wai-aria-1.2/ / https://www.w3.org/TR/2023/REC-wai-aria-1.2-20230606/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 焦点を受ける要素に role=presentation/none を付けても無視される（ユーザーエージェントの規範）。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S050 W3C WAI-ARIA 1.2（dialog ロール）

> Authors MUST provide an accessible name for a dialog, which can be done with the aria-label or aria-labelledby attribute. Authors SHOULD ensure that all dialogs (both modal and non-modal) have at least one focusable descendant element. Authors SHOULD focus an element in the modal dialog when it is displayed, and authors SHOULD manage focus of modal dialogs.

- 媒体・日付: W3C, Accessible Rich Internet Applications (WAI-ARIA) 1.2, W3C Recommendation 06 June 2023
- URL: https://www.w3.org/TR/wai-aria-1.2/ / https://www.w3.org/TR/2023/REC-wai-aria-1.2-20230606/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ダイアログの名前は必須、焦点の移動と管理は推奨（SHOULD）。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S051 W3C WAI-ARIA 1.2（status と alert）

> Authors SHOULD ensure an element with role status does not receive focus as a result of change in status.
>
> Alerts are assertive live regions, which means they cause immediate notification for assistive technology users.

- 媒体・日付: W3C, Accessible Rich Internet Applications (WAI-ARIA) 1.2, W3C Recommendation 06 June 2023
- URL: https://www.w3.org/TR/wai-aria-1.2/ / https://www.w3.org/TR/2023/REC-wai-aria-1.2-20230606/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: status は控えめな通知、alert は即時の割り込み。トーストに alert を多用しない判断の根拠。実際の読み上げは支援技術ごとに差がある（未検証）。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S052 W3C WAI, ARIA Authoring Practices Guide（Read Me First: No ARIA is better than Bad ARIA）

> No ARIA is better than Bad ARIA
>
> Incorrect ARIA misrepresents visual experiences, with potentially devastating effects on their corresponding non-visual experiences.

- 媒体・日付: W3C WAI, APG
- URL: https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 依頼にある「No ARIA is better than bad ARIA」の原文は、APG の節見出し「No ARIA is better than Bad ARIA」（Bad が大文字）。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用

### S053 W3C WAI, APG（Read Me First: A role is a promise）

> Unlike HTML input elements, ARIA roles do not cause browsers to provide keyboard behaviors or styling.

- 媒体・日付: W3C WAI, APG
- URL: https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: role を付けても操作は付かない。div に role=button を付けたらキー操作は自作が必要。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用

### S054 W3C WAI, APG（Read Me First: 支援技術とモバイルの対応）

> Testing assistive technology interoperability is essential before using code from this guide in production.
>
> Currently, this guide does not indicate which examples are compatible with mobile browsers or touch interfaces.
>
> some ARIA features are not supported in any mobile browser.

- 媒体・日付: W3C WAI, APG
- URL: https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: APG の例はブラウザー・支援技術の不具合の回避策を含まない。モバイル・タッチ対応は示していない。APG の限界の自己言及。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用

### S055 W3C WAI, APG（Introduction: APG is Not a Normative Standard）

> WCAG and ARIA are "W3C normative technical standards" while the APG is an "informative" resource.
>
> The APG does not specify normative requirements and thus does not have a conformance model.

- 媒体・日付: W3C WAI, APG
- URL: https://www.w3.org/WAI/ARIA/apg/about/introduction/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: APG は規範ではない（依頼の確認点）。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用

### S056 W3C WAI, APG（Introduction: キーボード操作の慣習）

> While those lists are not normative, the majority of such conventions are so well established that it is advisable to treat them as requirements.
>
> It is a known issue that some APG keyboard interaction models do not yet provide sufficient macOS-specific guidance.

- 媒体・日付: W3C WAI, APG
- URL: https://www.w3.org/WAI/ARIA/apg/about/introduction/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: キー操作の一覧は規範ではないが要件として扱うのが望ましい、と同時に macOS 向けが不足していると認める。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用

### S057 W3C WAI, APG（Introduction: APG is not a UI Design System）

> objectives do not include providing a comprehensive design system or production-ready code.

- 媒体・日付: W3C WAI, APG
- URL: https://www.w3.org/WAI/ARIA/apg/about/introduction/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 引用は原文の "it's objectives" の後半（原文の誤記 it's を避けて切り出した）。APG の例をそのまま製品の部品にしない根拠。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用

### S058 W3C WAI, APG Dialog (Modal) Pattern（キーボード操作）

> When a dialog opens, focus moves to an element inside the dialog.
>
> If focus is on the last tabbable element inside the dialog, moves focus to the first tabbable element inside the dialog.
>
> Escape: Closes the dialog.

- 媒体・日付: W3C WAI, APG
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: モーダル内で Tab が循環する（焦点の閉じ込め）。Escape で閉じる。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用

### S059 W3C WAI, APG Dialog (Modal) Pattern（閉じたときの焦点と破壊的操作）

> When a dialog closes, focus returns to the element that invoked the dialog unless either:
>
> If a dialog contains the final step in a process that is not easily reversible, such as deleting data or completing a financial transaction, it may be advisable to set focus on the least destructive action, especially if undoing the action is difficult or impossible.

- 媒体・日付: W3C WAI, APG ／ APG「Dialog (Modal) Pattern」、w3c/aria-practices@f14b2490a6728cda85fd7feafbd148b3c3eaf038（2026-11-13）、97 行 ／ APG「Dialog (Modal) Pattern」、w3c/aria-practices@f14b2490a6728cda85fd7feafbd148b3c3eaf038（2026-11-13）、91 行
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/patterns/dialog-modal/dialog-modal-pattern.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 閉じたら呼び出し元へ焦点を戻す。削除確認では最も破壊的でない操作に初期焦点を置く選択肢。 ライセンス: W3C の permissive license（ページ末尾の表記）。短い逐語引用 ／ 例外は「呼び出した要素がもう無い」場合と、作業の流れ上ほかの要素が妥当な場合。APG は作法の手引きであり規範（WCAG）ではない ／ 削除や決済の最終確認での初期焦点の考え方。Radix AlertDialog の文書とソースの食い違い（S231）を読むときの基準。

### S060 W3C ARIA in HTML（暗黙の意味の重複）

> It is NOT RECOMMENDED for authors to set the ARIA role and aria-* attributes to values that match the implicit ARIA semantics defined in either table. Doing so is unnecessary and can potentially lead to unintended consequences.

- 媒体・日付: W3C, ARIA in HTML, W3C Recommendation 11 August 2026
- URL: https://www.w3.org/TR/html-aria/ / https://www.w3.org/TR/2026/REC-html-aria-20260811/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: button に role=button のような重複を付けない。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S061 W3C ARIA in HTML（No role）

> If a cell in the third column includes the term No role it indicates that authors MUST NOT overwrite the implicit ARIA semantics, or native semantics of the HTML element.

- 媒体・日付: W3C, ARIA in HTML, W3C Recommendation 11 August 2026
- URL: https://www.w3.org/TR/html-aria/ / https://www.w3.org/TR/2026/REC-html-aria-20260811/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 要素ごとの許可表で「No role」の要素は role を上書きできない。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S062 W3C Using ARIA（First Rule of ARIA Use）

> If you can use a native HTML element [HTML] or attribute with the semantics and behavior you require already built in, instead of re-purposing an element and adding an ARIA role, state or property to make it accessible, then do so.

- 媒体・日付: W3C, Using ARIA, W3C Discontinued Draft 24 February 2026
- URL: https://www.w3.org/TR/using-aria/ / https://www.w3.org/TR/2026/DISC-using-aria-20260224/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 広く流通する「ARIA の第 1 規則」の原文。ただし文書自体は 2026-02-24 に Discontinued Draft（S063）。規範の根拠には ARIA 1.2（S047）と ARIA in HTML（S060・S061）を使う。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S063 W3C Using ARIA（文書の位置づけ）

> Using ARIA is a Discontinued Draft. the four rules of ARIA are kept for historical purposes and for easier reference, but there are no plans to continue work on this document.
>
> Publication as a Discontinued Draft implies that this document is no longer intended to advance or to be maintained. It is inappropriate to cite this document as other than abandoned work.

- 媒体・日付: W3C, Using ARIA, W3C Discontinued Draft 24 February 2026
- URL: https://www.w3.org/TR/using-aria/ / https://www.w3.org/TR/2026/DISC-using-aria-20260224/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 時点情報。原文の小文字 "the four rules" は原文どおり。今後は APG を参照せよと書く。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S064 W3C AccName 1.2（aria-labelledby の段）

> LabelledBy: Otherwise, if the current node has an aria-labelledby attribute that contains at least one valid IDREF, and the current node is not already part of an ongoing aria-labelledby or aria-describedby traversal, process its IDREFs in the order they occur:

- 媒体・日付: W3C, Accessible Name and Description Computation 1.2, W3C Working Draft 04 November 2026（勧告は 1.1, 2018-12-18）
- URL: https://www.w3.org/TR/accname-1.2/ / https://www.w3.org/TR/2026/WD-accname-1.2-20261104/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 名前の算出は LabelledBy → Embedded Control → AriaLabel → Host Language Label（label・alt など）→ Name From Content → Tooltip（title）の順に段を下りる（段の見出しの並びを raw で確認。要約は本 skill の整理）。作業草案のため時点情報。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S065 W3C AccName 1.2（tooltip 属性の段）

> Tooltip attributes are used only if nothing else, including subtree content, has provided results.

- 媒体・日付: W3C, Accessible Name and Description Computation 1.2, W3C Working Draft 04 November 2026（勧告は 1.1, 2018-12-18）
- URL: https://www.w3.org/TR/accname-1.2/ / https://www.w3.org/TR/2026/WD-accname-1.2-20261104/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: title 属性は最後の手段。アイコンボタンの名前を title だけに頼らない根拠。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S066 Heydon Pickering（Inclusive Components, Menus & Menu Buttons）

> Don’t use ARIA menu semantics in navigation menu systems.

- 媒体・日付: inclusive-components.design, 2017-05-10
- URL: https://inclusive-components.design/menus-menu-buttons/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の文。性質は論評。Carbon のメニュー（role=menu、アプリのメニュー）とは対象が違う。個人のブログ。ライセンス表示なし。短い引用に留める

### S067 Adrian Roselli

> A properly-coded web page navigation menu needs no ARIA.

- 媒体・日付: adrianroselli.com, 2017-10-23 初出・2026-09-30 更新（Don't Use ARIA Menu Roles for Site Nav）
- URL: https://adrianroselli.com/2017/10/dont-use-aria-menu-roles-for-site-nav.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の文。性質は論評。個人のブログ。ライセンス表示なし。短い引用に留める

### S068 Heydon Pickering（Inclusive Components, Tabbed Interfaces）

> There's really no right or wrong in inclusive design.

- 媒体・日付: inclusive-components.design, 2017-10-05
- URL: https://inclusive-components.design/tabbed-interfaces/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の文。性質は論評。タブの実装を 1 つの正解に決めず、利用者と文脈で選ぶ立場。Carbon のタブ（S161）の指定と併せて読む。個人のブログ。ライセンス表示なし。短い引用に留める

### S069 Heydon Pickering（Inclusive Components, Notifications）

> Notifications should only refer to things that are discoverable elsewhere in the updated interface.

- 媒体・日付: inclusive-components.design, 2018-02-27
- URL: https://inclusive-components.design/notifications/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 通知を見逃しても情報を失わない設計

### S070 Adrian Roselli

> Toasts are a pattern best used carefully and only after testing with users

- 媒体・日付: adrianroselli.com, 2020-01-14 初出・2026-08-21 更新（Defining 'Toast' Messages）
- URL: https://adrianroselli.com/2020/01/defining-toast-messages.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の文。性質は論評。同記事は既存のトーストで WCAG 監査を通るものは見つかっていないとも述べる。個人のブログ。ライセンス表示なし。短い引用に留める

### S071 W3C APG（Developing a Keyboard Interface: 選択が焦点に従う場合）

> the effect of having selection automatically follow focus can be devastating to the experience for keyboard and screen reader users
>
> A primary keyboard navigation convention common across all platforms is that the tab and shift + tab keys move focus from one UI component to another while other keys, primarily the arrow keys, move focus inside of components that include multiple focusable elements.
>
> If the content of panels is present in the DOM, then displaying a new panel is nearly instantaneous.
>
> When selection does not follow focus, the user changes which element is selected by pressing the Enter or Space key.
>
> if displaying a new panel causes a network request and possibly a page refresh

- 媒体・日付: APG「Developing a Keyboard Interface」、w3c/aria-practices@f14b2490a6728cda85fd7feafbd148b3c3eaf038（2026-11-13）、204 行
- URL: https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/practices/keyboard-interface/keyboard-interface-practice.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: パネルの表示に通信や再読み込みが伴う場合の話。内容が DOM にあれば自動で切り替えてよいとも書く。タブの自動／手動切り替えの既定値（Radix・React Aria・Headless UI は自動、MUI は手動）を評価する基準

## HTML と CSS

### S072 WHATWG HTML Living Standard（4.11.4 The dialog element）

> As with all HTML elements, it is not conforming to use the dialog element when attempting to represent another type of control. For example, context menus, tooltips, and popup listboxes are not dialog boxes, so abusing the dialog element to implement these patterns is incorrect.

- 媒体・日付: WHATWG, HTML Living Standard（Last Updated 16 November 2026）
- URL: https://html.spec.whatwg.org/multipage/interactive-elements.html#the-dialog-element
- URL（原稿）: https://html.spec.whatwg.org/multipage/interactive-elements.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: dialog 要素はメニュー・ツールチップに使わない。 ライセンス: WHATWG。取得した分冊ページにライセンス表記が無く未照合のため、短い逐語引用にとどめる

### S073 WHATWG HTML Living Standard（6.3 Inert subtrees）

> Inert nodes generally cannot be focused, and user agents do not expose the inert nodes to accessibility APIs or assistive technologies.
>
> While document is so blocked, every node that is connected to document, with the exception of the subject element and its flat tree descendants, must become inert.

- 媒体・日付: WHATWG, HTML Living Standard（Last Updated 16 November 2026）
- URL: https://html.spec.whatwg.org/multipage/interaction.html#inert-subtrees
- URL（原稿）: https://html.spec.whatwg.org/multipage/interaction.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: showModal() でモーダルにすると背後が inert になる（仕様上の挙動）。自作モーダルとの差。 ライセンス: WHATWG。取得した分冊ページにライセンス表記が無く未照合のため、短い逐語引用にとどめる

### S074 W3C Media Queries Level 5（prefers-reduced-motion）

> reduce Indicates that user has notified the system that they prefer an interface that removes or replaces the types of motion-based animation that either trigger discomfort for those with vestibular motion sensitivity, or distraction for those with attention deficits.

- 媒体・日付: W3C Working Draft, 19 February 2026
- URL: https://www.w3.org/TR/mediaqueries-5/ / https://www.w3.org/TR/2026/WD-mediaqueries-5-20260219/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 動きを減らす設定の仕様上の意味（前庭障害・注意の障害）。作業草案の時点情報。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S075 W3C Media Queries Level 5（forced-colors）

> active Indicates that forced colors mode is active: the user agent enforces a user-chosen limited color palette on the page,
>
> This does not necessarily indicate a preference for more contrast.

- 媒体・日付: W3C Working Draft, 19 February 2026
- URL: https://www.w3.org/TR/mediaqueries-5/ / https://www.w3.org/TR/2026/WD-mediaqueries-5-20260219/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 強制色モード（Windows のハイコントラスト等）は高コントラストの希望とは限らない。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S076 W3C CSS Values and Units Level 4（reference pixel）

> The reference pixel is the visual angle of one pixel on a device with a device pixel density of 96dpi and a distance from the reader of an arm’s length.

- 媒体・日付: W3C Working Draft, 12 March 2024
- URL: https://www.w3.org/TR/css-values-4/ / https://www.w3.org/TR/2024/WD-css-values-4-20240312/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: WCAG の「CSS pixel」は物理 px ではなく参照ピクセル。24 CSS px や 320 CSS px を端末の物理画素で測らない根拠。 ライセンス: W3C Software and Document License（TR の仕様。末尾の permissive document license の表記）。短い逐語引用

### S077 Scott O'Hara

> the dialog element has reached the tipping point of generally being the better option for web developers who need to implement dialogs in their web pages.

- 媒体・日付: scottohara.me, 2023-01-26（Use the dialog element (reasonably)）
- URL: https://www.scottohara.me/blog/2023/01/26/use-the-dialog-element.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の文。2019 年の同氏の記事は dialog 要素に慎重で、立場が時期で変わった（時点の注意）。個人のブログ。ライセンス表示なし。短い引用に留める
