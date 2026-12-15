# designer-accessibility 出典台帳: OSS・UI ライブラリの既定値・作り方の進め方

`sources.md` から主題別に分けた出典台帳の一部（S230〜S245 の 16 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## OSS・UI ライブラリの既定値

### S230 Radix Primitives（Dialog の文書）

> Focus is automatically trapped within modal.

- 媒体・日付: Radix Primitives 文書「Dialog」、radix-ui/website@402e749613ab2e7ab7139c65b0029842b0360f07（2026-10-07）、24 行
- URL: https://www.radix-ui.com/primitives/docs/components/dialog
- URL（原稿）: https://raw.githubusercontent.com/radix-ui/website/402e749613ab2e7ab7139c65b0029842b0360f07/data/primitives/docs/components/dialog.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ソース（radix-ui/primitives@eb3a2b7、dialog.tsx 342 行）でも、モーダル時に焦点の閉じ込めが開いている間有効。非モーダルでは閉じ込めない（383 行）。ライセンス MIT（GitHub API の判定。LICENSE ファイルの本文は未取得）

### S231 Radix Primitives（AlertDialog の文書。ソースとの食い違いあり）

> Event handler called when focus moves to the destructive action after

- 媒体・日付: Radix Primitives 文書「Alert Dialog」、radix-ui/website@402e749、235〜236 行（文は「opening」へ続く）
- URL: https://www.radix-ui.com/primitives/docs/components/alert-dialog
- URL（原稿）: https://raw.githubusercontent.com/radix-ui/website/402e749613ab2e7ab7139c65b0029842b0360f07/data/primitives/docs/components/alert-dialog.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 文書は「開いた後に焦点が破壊的な操作へ移る」と読めるが、ソース（radix-ui/primitives@eb3a2b7091293e27df8f9ba906632d8daa3d81a3、packages/react/alert-dialog/src/alert-dialog.tsx 113〜115 行）は開いたときに Cancel（cancelRef）へ焦点を移す。どちらが正しいとは決めず、食い違いとして両方を記録する。取得したソースでは Cancel に焦点を移し、これは APG（S059）の「最も破壊的でない操作」と合う。文書とソースはコミットも別で、描画して挙動を確かめてはいない

### S232 Radix Primitives（Toast の文書: ホットキーの発見しやすさ）

> It is up to you to ensure the discoverability of the hotkey

- 媒体・日付: Radix Primitives 文書「Toast」、radix-ui/website@402e749、106 行
- URL: https://www.radix-ui.com/primitives/docs/components/toast
- URL（原稿）: https://raw.githubusercontent.com/radix-ui/website/402e749613ab2e7ab7139c65b0029842b0360f07/data/primitives/docs/components/toast.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 既定のホットキーは F8（文書 129 行）、表示時間の既定は 5000 ミリ秒（文書 61 行）。ホットキーを利用者にどう知らせるかは作り手に任されている

### S233 React Aria（Toast の文書: 最短の表示時間）

> For accessibility, toasts should have a minimum timeout of 5 seconds

- 媒体・日付: React Aria 文書「Toast」、adobe/react-spectrum@360e35170568dfc99a2baaa78e6b7bdd36458d91（2026-11-13）、130 行
- URL: https://react-aria.adobe.com/Toast
- URL（原稿）: https://raw.githubusercontent.com/adobe/react-spectrum/360e35170568dfc99a2baaa78e6b7bdd36458d91/packages/dev/s2-docs/pages/react-aria/Toast.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「5 秒」はこのライブラリの目安であり、WCAG の数値ではない。続けて「Timers automatically pause when the user focuses or hovers over a toast.」とある。ライセンス Apache-2.0（GitHub API の判定）

### S234 MUI（Modal の文書）

> It properly manages focus; moving to the modal content, and keeping it there until the modal is closed.

- 媒体・日付: MUI 文書「Modal」、mui/material-ui@476b86779d62c937e36253db29c9d7475861889f（2026-11-14）、20 行
- URL: https://mui.com/material-ui/react-modal/
- URL（原稿）: https://raw.githubusercontent.com/mui/material-ui/476b86779d62c937e36253db29c9d7475861889f/docs/data/material/components/modal/modal.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同文書は名前付けについて「Be sure to add aria-labelledby」（112 行）と、作り手に任せている。ライセンス MIT（GitHub API の判定）

### S235 MUI（Tabs の文書: 手動切り替え）

> The components implement keyboard navigation using the "manual activation" behavior

- 媒体・日付: MUI 文書「Tabs」、mui/material-ui@476b86779d62c937e36253db29c9d7475861889f（2026-11-14）、185 行
- URL: https://mui.com/material-ui/react-tabs/
- URL（原稿）: https://raw.githubusercontent.com/mui/material-ui/476b86779d62c937e36253db29c9d7475861889f/docs/data/material/components/tabs/tabs.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自動切り替えは selectionFollowsFocus で選ぶ（186 行）。Radix・React Aria・Headless UI の既定（自動）と逆

### S236 MUI（Snackbars の文書: Esc で閉じる）

> The user should be able to dismiss Snackbars by pressing Escape

- 媒体・日付: MUI 文書「Snackbars」、mui/material-ui@476b86779d62c937e36253db29c9d7475861889f（2026-11-14）、132 行
- URL: https://mui.com/material-ui/react-snackbar/
- URL（原稿）: https://raw.githubusercontent.com/mui/material-ui/476b86779d62c937e36253db29c9d7475861889f/docs/data/material/components/snackbars/snackbars.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 原文では「Escape」が kbd 要素で囲まれている。照合語は「pressing」まで。自動で閉じる時間の既定は null（自動では閉じない。Snackbar.d.ts 104 行）

### S237 Bootstrap（Dropdowns の文書: ARIA の menu を付けない）

> Bootstrap does not expect (nor automatically add) any of the `role` and `aria-` attributes required for true ARIA menus.

- 媒体・日付: Bootstrap 5.3 文書「Dropdowns」、twbs/bootstrap タグ v5.3.9（349bdb50b8ab6782248c1b296443087cd7222ead）、17 行
- URL: https://getbootstrap.com/docs/5.3/components/dropdowns/
- URL（原稿）: https://raw.githubusercontent.com/twbs/bootstrap/349bdb50b8ab6782248c1b296443087cd7222ead/site/src/content/docs/components/dropdowns.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 理由として、ドロップダウンに検索欄やログインフォームなども入れられる汎用部品だから、と書く。矢印キーでの移動と Esc での閉じは備える（19 行）。原文の abbr 要素は照合時に除いている。main ブランチは v6 の開発中（v6.0.0-alpha.1 あり）なので、最新の安定版タグ v5.3.9 に固定した。ライセンス MIT（GitHub API の判定）

### S238 Bootstrap（Toasts の文書: ライブ領域は先に置く）

> If you dynamically generate both at the same time and inject them into the page, they will generally not be announced by assistive technologies.

- 媒体・日付: Bootstrap 5.3 文書「Toasts」、v5.3.9、265 行
- URL: https://getbootstrap.com/docs/5.3/components/toasts/
- URL（原稿）: https://raw.githubusercontent.com/twbs/bootstrap/349bdb50b8ab6782248c1b296443087cd7222ead/site/src/content/docs/components/toasts.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 直前の文は「the live region needs to be present in the markup before the toast is generated or updated」。role と aria-live の選び分けは作り手に任せる（267 行）。表示時間の既定は 5000 ミリ秒・自動で消える（329 行、js/src/toast.js 43〜44 行）

### S239 Bootstrap（Modal の文書: autofocus 属性）

> the `autofocus` HTML attribute has no effect in Bootstrap modals

- 媒体・日付: Bootstrap 5.3 文書「Modal」、v5.3.9、16 行
- URL: https://getbootstrap.com/docs/5.3/components/modal/
- URL（原稿）: https://raw.githubusercontent.com/twbs/bootstrap/349bdb50b8ab6782248c1b296443087cd7222ead/site/src/content/docs/components/modal.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 原文はリンク記法の中にある語なので、照合語は「has no effect in Bootstrap modals」にした。同文書は一度に開けるモーダルは 1 つ（13 行）、名前付けの aria-labelledby は作り手が付ける（520 行）と書く

### S240 Bootstrap（Navs and tabs の文書: 矢印キーで切り替わる）

> Once the currently active tab has focus, the cursor keys activate the previous/next tab.

- 媒体・日付: Bootstrap 5.3 文書「Navs and tabs」、v5.3.9、536 行
- URL: https://getbootstrap.com/docs/5.3/components/navs-tabs/
- URL（原稿）: https://raw.githubusercontent.com/twbs/bootstrap/349bdb50b8ab6782248c1b296443087cd7222ead/site/src/content/docs/components/navs-tabs.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自動切り替え。パネル自体を焦点可能にするかは作り手に任せる（539 行）。見た目がタブでも、ナビゲーションには tablist の役割を付けないよう注意している（240 行）

### S241 shadcn/ui（Toast の文書: 非推奨）

> The toast component has been deprecated. Use the sonner component instead.

- 媒体・日付: shadcn/ui 文書「Toast」（radix 版）、shadcn-ui/ui@e62c9435fff729a175f38983dee73b2cb4f6a069（2026-11-13）、8 行
- URL: https://ui.shadcn.com/docs/components/radix/toast
- URL（原稿）: https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/apps/v4/content/docs/components/radix/toast.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 原文の「sonner」はリンク記法の中なので、照合語は「Use the」まで。トーストの既定値は Sonner（emilkowalski/sonner@8e4662b）に依る（`library-defaults.md`）。

### S242 shadcn/ui（Data Table の文書: 部品ではなく手引き）

> It doesn't make sense to combine all of these variations into a single component

- 媒体・日付: shadcn/ui 文書「Data Table」（radix 版）、shadcn-ui/ui@e62c9435fff729a175f38983dee73b2cb4f6a069（2026-11-13）、22 行
- URL: https://ui.shadcn.com/docs/components/radix/data-table
- URL（原稿）: https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/apps/v4/content/docs/components/radix/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表は 1 つの部品として配らず、作り方の手引きとして示す、という方針。そのため並べ替えの見出しの例に aria-sort が無い（`library-defaults.md` の不在の記録）。照合語はアポストロフィの後から

### S243 Headless UI（README の自己紹介）

> completely unstyled, fully accessible

- 媒体・日付: tailwindlabs/headlessui@eea57cf46fd6767ed1059012f7073b88eb159fba（2026-04-13）、packages/@headlessui-react/README.md、6 行
- URL: https://github.com/tailwindlabs/headlessui/tree/main/packages/%40headlessui-react
- URL（原稿）: https://raw.githubusercontent.com/tailwindlabs/headlessui/eea57cf46fd6767ed1059012f7073b88eb159fba/packages/%40headlessui-react/README.md
- 取得日: 2026-11-16
- 検証区分: C
- 備考: ライブラリ自身の主張なので C。「fully accessible」を事実として使わない。文書サイト（headlessui.com）の原稿はリポジトリに無く、ソースだけを読んだ。最新リリースは @headlessui/react v2.2.10

## 作り方の進め方

### S244 Sarah Gibbons（Nielsen Norman Group）

> It is nearly impossible to improve a design without feedback from others. Their input helps you avoid mistakes and thus create higher quality work.

- 媒体・日付: Design Critiques: Encourage a Positive Culture to Improve Products（NN/g の記事、2016-10-23）
- URL: https://www.nngroup.com/articles/design-critiques/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 批評の目的。Jen の「批評の欠如」批判への実務側の答えの一つ

### S245 Hikaru Sudo（Goodpatch）

> 目的があいまいなまま進めてしまうと収束が難しくなり、場当たり的なピボットを繰り返して無駄なコストを払うことにもなりかねません。

- 媒体・日付: 生成AIが作るプロトタイプは、本当にサービスづくりの近道になるのか？
- URL: https://goodpatch.com/blog/2026-08-ai-prototype
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 目的（誰に・どんな課題・どうなるか）を仮説でも先に言葉にしておくと、収束の判断軸になる、という主張
