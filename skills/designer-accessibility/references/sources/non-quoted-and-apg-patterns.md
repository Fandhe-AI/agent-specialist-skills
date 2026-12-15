# designer-accessibility 出典台帳: 引用ではない参照（要旨のみ）・APG の個別パターン・補足の参照

`sources.md` から主題別に分けた出典台帳の一部（S246〜S256 の 11 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 引用ではない参照（要旨のみ）

逐語の引用を載せない項目（要旨のみ）。利用条件で逐語引用できないもの（SmartHR Design System）と、ソースのコードコメントの要旨。番号は本体と同じ連番。

### S246 SmartHR Design System（アクセシビリティのテスト）

- 要旨（逐語引用なし）: はじめて確かめるときは、サイトの中から最も確かめやすそうなページを 1 つ選んで始めるよう勧める（自社の確かめ方の手引き）。
- 媒体・日付: GitHub kufu/smarthr-design-system, commit 67705fce
- URL: https://smarthr.design/accessibility/guidelines/testing/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/67705fce99d87a0814c0bec403654c5e2164f7aa/src/content/articles/accessibility/guidelines/testing.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリ（kufu/smarthr-design-system）に LICENSE ファイルが無く、文書サイトの利用規約（https://smarthr.design/terms/ ）は、再配布を目的とする利用と、提供コンテンツを SmartHR Design System 以外のサイトに掲載・配布することを NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。

### S247 SmartHR Design System（ブラウザのズーム）

- 要旨（逐語引用なし）: ブラウザのズームで確かめるとき、対象の画面サイズが決まっていなければ 1280×800 px で確かめるよう定める。
- 媒体・日付: GitHub kufu/smarthr-design-system, commit 67705fce
- URL: https://smarthr.design/accessibility/guidelines/browser-zoom/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/67705fce99d87a0814c0bec403654c5e2164f7aa/src/content/articles/accessibility/guidelines/browser-zoom.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリ（kufu/smarthr-design-system）に LICENSE ファイルが無く、文書サイトの利用規約（https://smarthr.design/terms/ ）は、再配布を目的とする利用と、提供コンテンツを SmartHR Design System 以外のサイトに掲載・配布することを NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。ズーム 200%・文字サイズ 2 倍で確かめる社内基準の前提の画面サイズ。

### S248 React Aria（useTableColumnHeader のコメント: TalkBack と aria-sort）

- 要旨（逐語引用なし）: React Aria の表の列見出しの実装は、Android の TalkBack が aria-sort に対応していないという判断から、並べ替えの状態を aria-describedby の説明でも渡している（コメントの要旨）。
- 媒体・日付: adobe/react-spectrum@360e351、packages/react-aria/src/table/useTableColumnHeader.ts、101 行
- URL: https://github.com/adobe/react-spectrum/blob/360e35170568dfc99a2baaa78e6b7bdd36458d91/packages/react-aria/src/table/useTableColumnHeader.ts
- URL（原稿）: https://raw.githubusercontent.com/adobe/react-spectrum/360e35170568dfc99a2baaa78e6b7bdd36458d91/packages/react-aria/src/table/useTableColumnHeader.ts
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ソースのコメントであり、TalkBack の対応状況を独立に確かめたものではない（取得時点のライブラリ側の判断）。並べ替えの変化は useTable.ts 141 行で読み上げ（assertive）される。ソースのコードコメント（開発者が実装の意図を書いたメモで、公開の文書の文ではない）のため、逐語の引用をやめて要旨にした。要旨は本 skill の言葉。照合は短い照合語で、固定コミットの原稿に対して行った。

### S249 MUI（Modal.d.ts: 焦点の戻しを切る設定への注意）

- 要旨（逐語引用なし）: MUI の Modal の型定義は、disableAutoFocus を true にするとモーダルがスクリーンリーダーなどの支援技術から使いにくくなるとして、通常は true にしないよう注意している（コメントの要旨）。
- 媒体・日付: mui/material-ui@476b867、packages/mui-material/src/Modal/Modal.d.ts、64 行
- URL: https://github.com/mui/material-ui/blob/476b86779d62c937e36253db29c9d7475861889f/packages/mui-material/src/Modal/Modal.d.ts
- URL（原稿）: https://raw.githubusercontent.com/mui/material-ui/476b86779d62c937e36253db29c9d7475861889f/packages/mui-material/src/Modal/Modal.d.ts
- 取得日: 2026-11-16
- 検証区分: A
- 備考: disableAutoFocus の説明。同じ注意が 72 行（disableEnforceFocus）にもある。既定はいずれも false（＝焦点管理は有効）。ソースのコードコメント（開発者が実装の意図を書いたメモで、公開の文書の文ではない）のため、逐語の引用をやめて要旨にした。要旨は本 skill の言葉。照合は短い照合語で、固定コミットの原稿に対して行った。

### S250 Ant Design（useSorter のコメント: 並べ替えの読み上げ）

- 要旨（逐語引用なし）: Ant Design の表の並べ替えの実装は、どの列で並べ替えているかをスクリーンリーダーの利用者に伝えるために、並べ替え中の列に aria-sort を付けている（コメントの要旨）。
- 媒体・日付: ant-design/ant-design@80e9a95bf1db1210765371628e276c673c5014e9（2026-11-16）、components/table/hooks/useSorter.tsx、245 行
- URL: https://github.com/ant-design/ant-design/blob/80e9a95bf1db1210765371628e276c673c5014e9/components/table/hooks/useSorter.tsx
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/80e9a95bf1db1210765371628e276c673c5014e9/components/table/hooks/useSorter.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 並べ替え中の列にだけ aria-sort（ascending／descending）を付け（247 行）、並べ替えできる列には aria-description を付ける（250 行）。最新リリースは 6.7.0。ライセンス MIT（GitHub API の判定）。ソースのコードコメント（開発者が実装の意図を書いたメモで、公開の文書の文ではない）のため、逐語の引用をやめて要旨にした。要旨は本 skill の言葉。照合は短い照合語で、固定コミットの原稿に対して行った。

## APG の個別パターン

`w3c/aria-practices` の固定コミット（f14b2490a6728cda85fd7feafbd148b3c3eaf038、2026-11-13）の各パターンの原稿から、キー操作と役割の要点を逐語の短い引用で載せる。APG は規範ではない（S055）。

### S251 APG Tabs Pattern（キーボード操作と役割・状態）

> When focus moves into the tab list, places focus on the active tab element.
>
> When the tab list contains the focus, moves focus to the next element in the page tab sequence outside the tablist, which is the tabpanel unless the first element containing meaningful content inside the tabpanel is focusable.
>
> Left Arrow: moves focus to the previous tab. If focus is on the first tab, moves focus to the last tab.
>
> Home (Optional): Moves focus to the first tab.
>
> End (Optional): Moves focus to the last tab.
>
> It is recommended that tabs activate automatically when they receive focus as long as their associated tab panels are displayed without noticeable latency.
>
> When the tabpanel does not contain any focusable elements or the first element with content is not focusable, the tabpanel should set tabindex="0" to include it in the tab sequence of the page.
>
> The element that serves as the container for the set of tabs has role tablist.
>
> Each element that serves as a tab has role tab and is contained within the element with role tablist.
>
> Each element that contains the content panel for a tab has role tabpanel.
>
> Each element with role tab has the property aria-controls referring to its associated tabpanel element.
>
> The active tab element has the state aria-selected set to true and all other tab elements have it set to false.
>
> Each element with role tabpanel has the property aria-labelledby referring to its associated tab element.
>
> Right Arrow: Moves focus to the next tab. If focus is on the last tab element, moves focus to the first tab.

- 媒体・日付: W3C WAI, APG（w3c/aria-practices@f14b2490、2026-11-13）
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/tabs/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/patterns/tabs/tabs-pattern.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Tab の順路（タブの列に入る・タブパネルへ出る）、矢印・Home の動き、自動の切り替えの推奨条件、タブパネルの tabindex、tablist・tab・tabpanel の役割と aria-controls・aria-selected・aria-labelledby。Home・End は任意（Optional）と書かれている。APG は規範ではない（S055）。ライセンス: GitHub の判定は NOASSERTION で、ページ末尾は W3C Software and Document License にリンクする（「W3C の文書の権利表示」の節の ※）。短い逐語引用にとどめる

### S252 APG Menu Button Pattern（キーボード操作と役割・状態）

> Enter: opens the menu and places focus on the first menu item.
>
> Space: Opens the menu and places focus on the first menu item.
>
> The element that opens the menu has role button.
>
> The element with role button has aria-haspopup set to either menu or true.
>
> When the menu is displayed, the element with role button has aria-expanded set to true.
>
> When the menu is hidden, aria-expanded is set to false.
>
> The element that contains the menu items displayed by activating the button has role menu.

- 媒体・日付: W3C WAI, APG（w3c/aria-practices@f14b2490、2026-11-13）
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/patterns/menu-button/menu-button-pattern.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: メニューボタンの開き方と、button・aria-haspopup・aria-expanded・menu の役割。メニューが開いた後の操作は S253。APG は規範ではない（S055）。ライセンス: GitHub の判定は NOASSERTION で、ページ末尾は W3C Software and Document License にリンクする（「W3C の文書の権利表示」の節の ※）。短い逐語引用にとどめる

### S253 APG Menu and Menubar Pattern（キーボード操作と役割・状態）

> When a menu opens, or when a menubar receives focus, keyboard focus is placed on the first item.
>
> Tab and Shift + Tab do not move focus among the items in the menu.
>
> Escape: Close the menu that contains focus and return focus to the element or context, e.g., menu button or parent menuitem, from which the menu was opened.
>
> Disabled menu items are focusable but cannot be activated.
>
> The element serving as the menu has a role of either menu or menubar.
>
> When a menu item is disabled, aria-disabled is set to true.

- 媒体・日付: W3C WAI, APG（w3c/aria-practices@f14b2490、2026-11-13）
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/menubar/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/patterns/menubar/menu-and-menubar-pattern.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: メニューが開いたときの焦点、Tab が項目の間を動かないこと、Esc、無効な項目が焦点を受けること。APG の menu は、OS のメニューのように振る舞うウィジェット（サイトのナビゲーションの話ではない）。APG は規範ではない（S055）。ライセンス: GitHub の判定は NOASSERTION で、ページ末尾は W3C Software and Document License にリンクする（「W3C の文書の権利表示」の節の ※）。短い逐語引用にとどめる

### S254 APG Combobox Pattern（キーボード操作と役割・状態）

> Tab: The combobox is in the page Tab sequence.
>
> Escape: Dismisses the popup if it is visible.
>
> Alt + Down Arrow (Optional): If the popup is available but not displayed, displays the popup without moving focus.
>
> The element that serves as an input and displays the combobox value has role combobox.
>
> The combobox element has aria-controls set to a value that refers to the element that serves as the popup.
>
> The popup is an element that has role listbox, tree, grid, or dialog.
>
> When the combobox popup is not visible, the element with role combobox has aria-expanded set to false.
>
> When a descendant of a listbox, grid, or tree popup is focused, DOM focus remains on the combobox and the combobox has aria-activedescendant set to a value that refers to the focused element within the popup.

- 媒体・日付: W3C WAI, APG（w3c/aria-practices@f14b2490、2026-11-13）
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/combobox/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/patterns/combobox/combobox-pattern.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: コンボボックスの Tab の順路、Esc、Alt + Down Arrow、combobox の役割・aria-controls・aria-expanded・aria-activedescendant、ポップアップの役割。APG は規範ではない（S055）。ライセンス: GitHub の判定は NOASSERTION で、ページ末尾は W3C Software and Document License にリンクする（「W3C の文書の権利表示」の節の ※）。短い逐語引用にとどめる

### S255 APG Disclosure (Show/Hide) Pattern（キーボード操作と役割・状態）

> Enter: activates the disclosure control and toggles the visibility of the disclosure content.
>
> Space: activates the disclosure control and toggles the visibility of the disclosure content.
>
> The element that shows and hides the content has role button.
>
> When the content is visible, the element with role button has aria-expanded set to true.
>
> When the content area is hidden, it is set to false.

- 媒体・日付: W3C WAI, APG（w3c/aria-practices@f14b2490、2026-11-13）
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/patterns/disclosure/disclosure-pattern.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 開閉のボタンの操作と、button・aria-expanded。APG は規範ではない（S055）。ライセンス: GitHub の判定は NOASSERTION で、ページ末尾は W3C Software and Document License にリンクする（「W3C の文書の権利表示」の節の ※）。短い逐語引用にとどめる

### S256 APG Tree View Pattern（キーボード操作と役割・状態）

> Right arrow: When focus is on a closed node, opens the node; focus does not move.
>
> Down Arrow: Moves focus to the next node that is focusable without opening or closing a node.
>
> All tree nodes are contained in or owned by an element with role tree.
>
> Each element serving as a tree node has role treeitem.
>
> Each element with role treeitem that serves as a parent node has aria-expanded set to false when the node is in a closed state and set to true when the node is in an open state.

- 媒体・日付: W3C WAI, APG（w3c/aria-practices@f14b2490、2026-11-13）
- URL: https://www.w3.org/WAI/ARIA/apg/patterns/treeview/
- URL（原稿）: https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/content/patterns/treeview/treeview-pattern.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ツリーの矢印の操作と、tree・treeitem・aria-expanded の役割・状態。APG は規範ではない（S055）。ライセンス: GitHub の判定は NOASSERTION で、ページ末尾は W3C Software and Document License にリンクする（「W3C の文書の権利表示」の節の ※）。短い逐語引用にとどめる

## 補足の参照（引用しないもの）

番号を振らず、事実の根拠や要旨だけに使う参照。いずれも 2026-11-16 に取得した。

| 項目 | 内容（本 skill の要旨） | URL |
|------|------------------------|-----|
| Carbon のメニュー | Carbon のメニューは、アプリのメニューとして role=menu を使う。サイトのナビゲーションに role=menu を使わないという Pickering（S066）・Roselli（S067）の論評とは対象が違う | https://carbondesignsystem.com/components/menu/accessibility/ |
| W3C の書き起こし | 基本の書き起こしと、視覚情報を含む説明つきの書き起こしの違い（Updated 17 September 2024） | https://www.w3.org/WAI/media/av/transcripts/ |
| Scott O'Hara（2019） | `dialog` 要素の使用に慎重だった時期の記事。2023 年の記事（S077）と立場が変わった | https://www.scottohara.me/blog/2019/03/05/open-dialog.html |
| WebAIM の VoiceOver・JAWS の記事 | VoiceOver は Control＋Option を修飾キーにする。慣れるまで数時間かかる見込みと記載（VoiceOver 2026-06-17 更新、JAWS 2020-09-28 更新） | https://webaim.org/articles/voiceover/ ・ https://webaim.org/articles/jaws/ |
| TalkBack・VoiceOver（iPhone）のジェスチャー | 複数指のジェスチャーは対応端末と版に依存する。端末差があるので実機で確かめる | https://support.google.com/accessibility/android/answer/6283677?hl=en ・ https://support.apple.com/guide/iphone/learn-voiceover-gestures-iph3e2e2281/ios |
| WebAIM Screen Reader User Survey #10 | 2024 年 1 月の調査。#11（S119）との比較に使う | https://webaim.org/projects/screenreadersurvey10/ |
| Microsoft Inclusive Design Toolkit | 障害を「人と環境の不一致」として捉える考え方と、恒久的・一時的・状況的の 3 つを並べる Persona Spectrum。CC BY-NC-ND のため、逐語・翻訳・図の転載をしない | https://download.microsoft.com/download/b/0/d/b0d4bf87-09ce-4417-8f28-d60703d672ed/inclusive_toolkit_manual_final.pdf |
| ETSI EN 301 549・ISO/IEC 40500・JIS X 8341-3 の規格本文 | 本文を引用しない（ETSI は著作権表示が複製を禁じる。ISO は取得時に HTTP 403。JIS は転載不可）。WCAG 2.2 の版との関係は S041 と WAIC の記述で示す | - |
