# OSS・UI ライブラリのアクセシビリティの既定値の台帳（時点情報）

ダイアログ・確認ダイアログ・メニュー・タブ・コンボボックス・トースト・表の並べ替えを OSS や UI ライブラリで作るとき、「何もしないと焦点・役割・読み上げがどうなるか」と「既定のままだと弱い点」を確かめるための台帳。「このライブラリのダイアログはアクセシブルか」「トーストは読み上げられるか」と相談されたときに開く。ライブラリを選ぶための比較表でも、優劣の評価でもない。出典の詳細（引用原文・URL・検証区分）は `sources.md` を参照する。`../SKILL.md` の「既定値の点検」から開く。

## 読み方（先に読む）

- 時点情報: 値は下の「版と取得日」の版のもの。版で変わる。使う前に自分の版で確かめる
- 列の意味: 「既定値」と「根拠」は取得した原稿（文書またはソース）に書かれていた事実に限る。「既定のままだと弱い点」は本 skill の整理（推測を含む）で、出典の事実ではない
- 根拠の書き方: `文書` は利用者向け文書の原稿、`ソース` は実装。`パス:行` の URL は、「版と取得日」の原稿 URL の接頭辞にパスを足したもの。S 番号があれば `sources.md` に逐語の引用がある（ソースのコメントの 3 件は要旨のみ。「引用ではない参照」）
- S 番号の無い値は、固定コミットの原稿のパス:行で再確認できる値で、引用ブロックには無い。S 番号のある値でも、引用ブロックにあるのは、その番号の語だけである
- 文書とソースが食い違う場合は、どちらかに寄せず両方を書く（Radix AlertDialog）
- 「既定に無い」と言えるのは「不在の記録」の範囲だけ。範囲外の「見当たらない」は不在と主張しない
- 写さない: コード・見た目は写さない。拾うのは既定値と、作り手に任されている点だけ
- ライブラリの自己紹介（「fully accessible」など）は事実として使わない（S243）
- 基準: 焦点の戻し・初期焦点・選択が焦点に従うかの評価は APG（S059・S071）を、通知の読み上げは WCAG 2.2 の 4.1.3（S031）を物差しにする。APG は作法の手引きで、規範ではない。トーストの自動消去を 2.2.1（S046）に結びつけるのは本 skill の整理（推測）である

## 版と取得日

| ライブラリ | 版（コミット） | コミット日 | 最新リリース（参考） | 取得日 | ライセンス | 原稿 URL の接頭辞 |
|---|---|---|---|---|---|---|
| Radix Primitives（文書） | radix-ui/website@402e749 | 2026-10-07 | - | 2026-11-16 | MIT | https://raw.githubusercontent.com/radix-ui/website/402e749613ab2e7ab7139c65b0029842b0360f07/ |
| Radix Primitives（ソース） | radix-ui/primitives@eb3a2b7 | 2026-10-14 | - | 2026-11-16 | MIT | https://raw.githubusercontent.com/radix-ui/primitives/eb3a2b7091293e27df8f9ba906632d8daa3d81a3/ |
| React Aria（文書・ソース） | adobe/react-spectrum@360e351 | 2026-11-13 | - | 2026-11-16 | Apache-2.0 | https://raw.githubusercontent.com/adobe/react-spectrum/360e35170568dfc99a2baaa78e6b7bdd36458d91/ |
| Headless UI（ソースのみ） | tailwindlabs/headlessui@eea57cf | 2026-04-13 | @headlessui/react v2.2.10 | 2026-11-16 | MIT | https://raw.githubusercontent.com/tailwindlabs/headlessui/eea57cf46fd6767ed1059012f7073b88eb159fba/packages/%40headlessui-react/ |
| MUI（Material UI） | mui/material-ui@476b867 | 2026-11-14 | v9.5.0 | 2026-11-16 | MIT | https://raw.githubusercontent.com/mui/material-ui/476b86779d62c937e36253db29c9d7475861889f/ |
| shadcn/ui | shadcn-ui/ui@e62c943 | 2026-11-13 | - | 2026-11-16 | MIT | https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/ |
| Sonner（shadcn/ui のトースト） | emilkowalski/sonner@8e4662b | 2026-08-10 | - | 2026-11-16 | MIT | https://raw.githubusercontent.com/emilkowalski/sonner/8e4662b39255120b62138312058f5d77c0139a5e/ |
| Bootstrap | twbs/bootstrap タグ v5.3.9（349bdb5） | 2026-11-11 | v5.3.9（main は v6 の開発中。v6.0.0-alpha.1 あり） | 2026-11-16 | MIT | https://raw.githubusercontent.com/twbs/bootstrap/349bdb50b8ab6782248c1b296443087cd7222ead/ |
| Ant Design | ant-design/ant-design@80e9a95 | 2026-11-16 | 6.7.0 | 2026-11-16 | MIT | https://raw.githubusercontent.com/ant-design/ant-design/80e9a95bf1db1210765371628e276c673c5014e9/ |
| APG（物差し） | w3c/aria-practices@f14b249 | 2026-11-13 | - | 2026-11-16 | 未確認（GitHub の判定は NOASSERTION。W3C 文書一般の前提では W3C Document License） | https://raw.githubusercontent.com/w3c/aria-practices/f14b2490a6728cda85fd7feafbd148b3c3eaf038/ |

- Bootstrap だけタグに固定したのは、既定ブランチ（main）が v6 の開発版で、利用者の多くが使う 5.3 系と中身が違うため
- Radix は文書（website）とソース（primitives）が別リポジトリ・別コミット
- Headless UI は文書サイトの原稿がリポジトリに無いため、ソースだけを読んだ
- ライセンスは GitHub API（`repos/<repo>/license`）の判定で、既定ブランチのもの。固定コミットの LICENSE 本文は読んでいない

## 既定値の台帳

「既定のままだと弱い点」の列は、すべて本 skill の整理である。

### 1. モーダルダイアログ（焦点の閉じ込め・初期焦点・戻し・名前）

| ライブラリ | 版 | 取得日 | 観点 | 既定値 | 根拠（出典 URL と行） | 既定のままだと弱い点（整理） |
|---|---|---|---|---|---|---|
| Radix Dialog | primitives@eb3a2b7 / website@402e749 | 2026-11-16 | 閉じ込めと戻し | モーダル時は開いている間、焦点を閉じ込める。閉じたら開いたボタンへ戻す。非モーダルでは閉じ込めない | ソース packages/react/dialog/src/dialog.tsx:342・344-347・383、文書 data/primitives/docs/components/dialog.mdx:24・262-266（S230） | 戻し先のボタンが閉じた後に消える作り（一覧の行の削除など）では、戻し先を自分で決める必要がある |
| Radix Dialog | 同上 | 2026-11-16 | 外を隠す・名前 | 外側は aria-modal ではなく hideOthers で支援技術から隠す。aria-labelledby は Title がある場合だけ付く | ソース dialog.tsx:332・494 | Title を省くと名前の無いダイアログになる。取得した dialog.tsx の警告は Title が複数の場合だけ（不在の記録） |
| React Aria Modal | react-spectrum@360e351 | 2026-11-16 | 閉じ込めと戻し | 焦点を閉じ込め（contain）、閉じたら戻す（restoreFocus） | ソース packages/react-aria/src/overlays/Overlay.tsx:78、useModalOverlay.ts:83 | FocusScope を単体で使う場合、contain と restoreFocus は指定しないと効かない（文書 FocusScope.mdx:28・58） |
| React Aria Modal | 同上 | 2026-11-16 | 閉じ方 | 外側のクリックで閉じない（isDismissable の既定 false）。Esc で閉じる（isKeyboardDismissDisabled の既定 false）。外側を隠す処理（ariaHideOutside）に shouldUseInert: true を渡している | ソース useModalOverlay.ts:29・35・92 | 外側クリックで閉じたい場合は明示が要る。逆に閉じない既定は誤操作に強い |
| Headless UI Dialog | headlessui@eea57cf | 2026-11-16 | 役割・閉じ込め | role は dialog、開いている間 aria-modal を付け、外側を inert にする。焦点の閉じ込め（Tab の循環）と戻しが有効 | ソース src/components/dialog/dialog.tsx:130・208・288・293-307 | 初期焦点の処理はタッチ端末かどうかで分岐する（294 行）。端末ごとに確かめる |
| Headless UI Dialog | 同上 | 2026-11-16 | 初期焦点 | autoFocus の既定 true | ソース dialog.tsx:131 | どの要素に最初に焦点が来るかは中身の並び次第。確認ダイアログでは取り消し側を先に置くか明示する |
| MUI Modal / Dialog | material-ui@476b867 | 2026-11-16 | 閉じ込めと戻し | 開いたら中へ焦点を移し、閉じるまで閉じ込め、閉じたら戻す（disableAutoFocus・disableEnforceFocus・disableRestoreFocus の既定はいずれも false） | 文書 docs/data/material/components/modal/modal.md:20・97-105（S234）、ソース packages/mui-material/src/Modal/Modal.d.ts:66・74・85（S249） | 既定は良いが、無効にする設定が同じ面にある。型のコメントは無効化を勧めない（S249） |
| MUI Modal | 同上 | 2026-11-16 | 名前 | aria-labelledby は作り手が付ける | 文書 modal.md:112 | 付け忘れると名前が無い |
| Bootstrap Modal | v5.3.9 | 2026-11-16 | 役割・初期焦点 | role="dialog" は JS が付ける。focus の既定 true で、開くとモーダル要素そのものに焦点を移す。autofocus 属性は効かない | 文書 site/src/content/docs/components/modal.mdx:16・520・803（S239）、ソース js/src/util/focustrap.js:27・67-68 | 最初の入力欄へ焦点を置きたい場合は、表示後のイベントで自分で移す |
| Bootstrap Modal | 同上 | 2026-11-16 | 閉じ込めと戻し | focus の既定 true のとき、表示の遷移が終わった時点で焦点の閉じ込めを始める（focus を false にすると閉じ込めない）。閉じたときの戻しは、data 属性のボタンで開いた場合だけ（data-api のクリック処理で、閉じた後に開いたボタンへ戻す）。焦点トラップの解除自体は焦点を戻さない | ソース js/src/modal.js:13・72・193-195・352-354、js/src/util/focustrap.js:78-84 | JS から開いた場合は、閉じた後の焦点が戻らない（modal.js と focustrap.js の範囲で確かめた）。自分で戻す |
| Bootstrap Modal | 同上 | 2026-11-16 | 名前・重ね | aria-labelledby は作り手が付ける。モーダルは一度に 1 つ（入れ子は非対応） | 文書 modal.mdx:13・520 | 確認の上に確認を重ねる設計ができない |
| Ant Design Modal | ant-design@80e9a95 | 2026-11-16 | 閉じ込めと戻し | 焦点の閉じ込め（focusable.trap）は、マスクが有効なら true。マスクは mask={false} にしない限り有効なので、既定では true。閉じたら開いた要素へ戻す（focusTriggerAfterClose の既定 true）。Esc で閉じる（keyboard の既定 true） | ソース components/drawer/useFocusable.ts:17-18、components/modal/Modal.tsx:127・135-139、components/_util/hooks/useMergedMask.ts（enabled !== false）、文書 components/modal/index.en-US.md:61・64・66 | マスクを外すと閉じ込めも外れる。見た目の変更が焦点の扱いを変える |
| Ant Design Modal.confirm など | 同上 | 2026-11-16 | 初期焦点 | autoFocusButton の既定は ok（実行側のボタン） | 文書 index.en-US.md:107・115（Modal.method() の節） | 削除の確認でも実行側に焦点が来る。APG は、取り消しにくい操作では、最も破壊的でない操作への初期焦点を選択肢に挙げる（S059）。cancel を指定する |

### 2. 確認ダイアログ（alertdialog）

| ライブラリ | 版 | 取得日 | 観点 | 既定値 | 根拠（出典 URL と行） | 既定のままだと弱い点（整理） |
|---|---|---|---|---|---|---|
| Radix AlertDialog | website@402e749 / primitives@eb3a2b7 | 2026-11-16 | 初期焦点（食い違い） | 文書: 「開いた後に破壊的な操作へ焦点が移る」と読める説明。ソース: 開いたときに Cancel へ焦点を移す | 文書 data/primitives/docs/components/alert-dialog.mdx:235-236（S231）、ソース packages/react/alert-dialog/src/alert-dialog.tsx:113-115 | 文書を信じて「実行ボタンに焦点が来る」前提で文言や順序を組むと、取得したソース（Cancel）とずれる。文書とソースはコミットも別で、描画しては確かめていない。自分の版で挙動を確かめる |
| Radix AlertDialog | primitives@eb3a2b7 | 2026-11-16 | 閉じ方 | 外側のクリック・外側の操作では閉じない | ソース alert-dialog.tsx:117-118 | 意図的。閉じる手段は Cancel と Esc |

### 3. メニュー（ドロップダウン）

| ライブラリ | 版 | 取得日 | 観点 | 既定値 | 根拠（出典 URL と行） | 既定のままだと弱い点（整理） |
|---|---|---|---|---|---|---|
| Radix DropdownMenu | website@402e749 | 2026-11-16 | モーダル性・循環 | modal の既定 true（外側の操作を無効にし、支援技術にはメニューだけを見せる）。矢印キーの端での循環（loop）の既定 false。文字入力で項目へ飛ぶ | 文書 data/primitives/docs/components/dropdown-menu.mdx:121-130・237-243 | 端で止まる。長いメニューでは loop を検討する |
| Headless UI Menu | headlessui@eea57cf | 2026-11-16 | 役割・文字入力 | role は menu。文字入力の検索は 350 ミリ秒で消える | ソース src/components/menu/menu.tsx:525・552 | menu の役割は操作の一覧向け。ナビゲーションのリンク集に使うと役割が合わない（APG の menu の範囲。整理） |
| MUI Menu | material-ui@476b867 | 2026-11-16 | 初期焦点 | 項目の選択に使う場合、開くと選択中の項目に焦点を置く | 文書 docs/data/material/components/menus/menus.md:49 | 選択用でない操作メニューでの初期焦点は文書のこの行では分からない |
| Bootstrap Dropdown | v5.3.9 | 2026-11-16 | 役割 | ARIA の menu の役割・属性を付けない（汎用部品だから）。矢印キーの移動と Esc での閉じは備える | 文書 site/src/content/docs/components/dropdowns.mdx:15-19（S237） | 操作メニューとして使うなら role と aria- を作り手が付ける。WebAIM Million は role="menu" の 22% が必要なマークアップと操作を欠くと報告（S145。相関） |
| Ant Design Dropdown | ant-design@80e9a95 | 2026-11-16 | 文書の記述 | 文書にキーボード操作・ARIA の説明が無い（不在の記録）。子要素が onFocus などのイベントを受け取れることを求める | 文書 components/dropdown/index.en-US.md:69 | 挙動は描画して確かめる（ソースは取得していない） |

### 4〜7 と、不在の記録・既定値の点検・改訂のしかた

台帳の 4（タブ）・5（コンボボックス）・6（トースト・通知）・7（表の並べ替え）と、不在の記録・既定値の点検・改訂のしかた・関連は [library-defaults-tabs-toasts.md](library-defaults-tabs-toasts.md) に分けた。
