# 例: 絞り込み・保存したビュー・一括操作（案件一覧） — コード断片

`filters-views-bulk-actions.md` から分けた「コード断片」の節。依頼・構成などの本体は [filters-views-bulk-actions.md](filters-views-bulk-actions.md) を見る。

## コード断片

1 ファイルの HTML。ブラウザーで開くとそのまま動く。外部のライブラリ・フォント・画像・計測は使わない。データの描画は `textContent` と要素の組み立てで行い、生のデータを `innerHTML` に入れない。ダークは `prefers-color-scheme` で切り替える。「今日」と利用者は固定してある。URL の末尾に `#page=3` でページの件数、`#rows=0` で案件なしにして見られる。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>こがね案件管理 案件一覧（絞り込み・ビュー・一括操作）</title>
<style>
:root { color-scheme: light dark; --bg: #f1f0ea; --surface: #fbfaf6; --head: #e7e6dc; --hover: #f0efe6; --sel: #e4e9c6; --text: #25251e; --text-2: #52524a; --line: #76755f; --rule: #d2d1c4;
  --accent: #55631a; --on-accent: #ffffff; --over: #9b1c22; --over-bg: #f9e3e1; --act: #7a4a00; --act-bg: #f8e8c6; --prog: #234f7d; --prog-bg: #dfeaf6; --done: #17604d; --done-bg: #dcefe8; --hold: #4f4f46; --hold-bg: #e6e5dc; }
@media (prefers-color-scheme: dark) { :root { --bg: #171814; --surface: #1f201b; --head: #2a2b24; --hover: #272820; --sel: #2f3718; --text: #ecebe1; --text-2: #b9b8aa; --line: #98978a; --rule: #3a3b32; --accent: #b9c96b; --on-accent: #1a2005; --over: #ff9f98; --over-bg: #3d1f1e; --act: #f2bf63; --act-bg: #392a0c; --prog: #9cc4f0; --prog-bg: #1b2b3e; --done: #86d6b8; --done-bg: #173128; --hold: #bdbcae; --hold-bg: #33332c; } }
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text); font: 0.875rem/1.5 system-ui, "Hiragino Sans", "Yu Gothic", "Noto Sans JP", sans-serif; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
[hidden] { display: none !important; }
.page { max-width: 90rem; margin: 0 auto; padding: 0.75rem 1rem 2rem; }
h1 { margin: 0 0 0.5rem; font-size: 1.125rem; }
h1 small { margin-left: 0.5rem; color: var(--text-2); font-weight: 400; font-size: 0.8125rem; }
button, select, input { font: inherit; color: inherit; }
button, select { min-height: 2rem; padding: 0.25rem 0.625rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; cursor: pointer; }
button:disabled { color: var(--text-2); border-style: dashed; cursor: default; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.vgroups { display: flex; flex-wrap: wrap; gap: 0.375rem 1rem; align-items: center; }
.vgroup { display: flex; flex-wrap: wrap; gap: 0.375rem; align-items: center; }
.vgroup > span { color: var(--text-2); font-size: 0.8125rem; }
.vgroup button[aria-pressed="true"] { background: var(--accent); color: var(--on-accent); border-color: var(--accent); font-weight: 700; }
.vgroup small { margin-left: 0.25rem; font-size: 0.75rem; }
.viewline { margin: 0.375rem 0; color: var(--text-2); }
.filters { margin: 0.25rem 0; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; }
.filters summary { padding: 0.375rem 0.625rem; cursor: pointer; font-weight: 600; }
.fgrid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 11rem), 1fr)); gap: 0.5rem 1rem; padding: 0.25rem 0.625rem 0.625rem; align-items: end; }
.fgrid label { display: grid; gap: 0.125rem; min-width: 0; }
.fgrid select { width: 100%; }
.fgrid .chk { display: flex; align-items: center; gap: 0.375rem; min-height: 2rem; }
.fgrid input[type=checkbox], td input[type=checkbox], th input[type=checkbox] { width: 1.125rem; height: 1.125rem; margin: 0; accent-color: var(--accent); }
.chips { display: flex; flex-wrap: wrap; gap: 0.375rem; margin: 0.375rem 0; padding: 0; list-style: none; align-items: center; }
.chips li { display: inline-flex; align-items: center; max-width: 100%; border: 1px solid var(--line); border-radius: 999px; background: var(--surface); }
.chips li span { padding: 0.125rem 0.25rem 0.125rem 0.625rem; overflow-wrap: anywhere; }
.chips li button { min-height: 1.75rem; min-width: 1.75rem; padding: 0; border: 0; border-radius: 999px; background: none; }
.bulk { display: flex; flex-wrap: wrap; align-items: center; gap: 0.5rem 0.75rem; margin: 0.5rem 0; padding: 0.375rem 0.625rem; background: var(--head); border: 1px solid var(--line); border-radius: 6px; }
.bulk .picked { margin: 0; flex: 1 1 14rem; }
.bulk .ops { display: flex; flex-wrap: wrap; gap: 0.375rem; align-items: center; }
.link { padding: 0 0.25rem; border: 0; background: none; color: var(--accent); text-decoration: underline; text-underline-offset: 3px; min-height: 1.5rem; }
.danger { border: 2px solid var(--over); background: var(--over-bg); color: var(--over); font-weight: 700; }
.result { margin: 0.5rem 0; padding: 0.5rem 0.75rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; }
.result p { margin: 0 0 0.25rem; } .result ul { margin: 0.25rem 0; padding-left: 1.25rem; }
.tw { position: relative; overflow-x: auto; }   /* 200% など表が収まらないときだけ、表の中で横に動く。焦点が入るのでキーボードで動かせる */
table { width: 100%; border-collapse: separate; border-spacing: 0; background: var(--surface); }
caption { padding: 0.375rem 0.5rem; text-align: left; font-weight: 700; }
th, td { padding: 0.375rem 0.625rem; text-align: left; vertical-align: top; border-bottom: 1px solid var(--rule); }
thead th { background: var(--head); border-bottom: 1px solid var(--line); font-weight: 600; vertical-align: bottom; }
th[scope="row"] { font-weight: 400; }
.num { text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap; }
.date { white-space: nowrap; font-variant-numeric: tabular-nums; }
.rel { display: block; color: var(--text-2); font-size: 0.8125rem; }
.dash { color: var(--text-2); }
.c-sel { width: 2.25rem; padding-right: 0; }
.c-case { width: 38%; }
.case { min-width: 0; overflow-wrap: anywhere; }
.case-no { font-weight: 700; font-variant-numeric: tabular-nums; color: var(--accent); }
.cust { margin-left: 0.5rem; }
.title { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; line-clamp: 2; overflow: hidden; color: var(--text-2); font-size: 0.8125rem; }
.st { display: inline-flex; gap: 0.25rem; padding: 0 0.5rem; border: 1px solid currentColor; border-radius: 4px; white-space: nowrap; font-weight: 600; font-size: 0.8125rem; }
.st-over { color: var(--over); background: var(--over-bg); } .st-act { color: var(--act); background: var(--act-bg); } .st-prog { color: var(--prog); background: var(--prog-bg); }
.st-done { color: var(--done); background: var(--done-bg); } .st-hold { color: var(--hold); background: var(--hold-bg); }
tbody tr.is-selected > * { background: var(--sel); }
.empty { padding: 1rem 0.75rem; background: var(--surface); border-bottom: 1px solid var(--rule); } .empty p { margin: 0 0 0.5rem; }
.pager { display: flex; flex-wrap: wrap; gap: 0.25rem 0.5rem; align-items: center; margin: 0.5rem 0; }
dialog { max-width: min(30rem, calc(100vw - 2rem)); padding: 1rem; background: var(--surface); color: var(--text); border: 1px solid var(--line); border-radius: 8px; }
dialog::backdrop { background: rgb(0 0 0 / 0.5); } dialog h2 { margin: 0 0 0.5rem; font-size: 1rem; }
dialog input[type=text] { width: 100%; min-height: 2rem; padding: 0.25rem 0.5rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; }
dialog .acts { display: flex; flex-wrap: wrap; justify-content: flex-end; gap: 0.5rem; margin-top: 0.75rem; }
@media (max-width: 59.99rem) {   /* 列を減らす。選択の列と一括操作は広い画面だけ */
  .page { padding: 0.5rem 0.75rem 1.5rem; }
  .c-sel, .c-owner, .c-amount, .c-unpaid, .bulk { display: none; }
  .c-case { width: auto; }
  th, td { padding: 0.375rem 0.375rem; }
  .cust { display: block; margin-left: 0; }
}
</style>
</head>
<body>
<div class="page">
  <h1>案件一覧<small>こがね案件管理（架空）。今日は 2026/11/16、利用者は小野寺 隆（工程管理の担当）として表示する</small></h1>
  <div class="vgroups" role="group" aria-label="ビュー">
    <div class="vgroup" id="v-shared" role="group" aria-label="共有のビュー"><span>共有</span></div>
    <div class="vgroup" id="v-mine" role="group" aria-label="自分用のビュー"><span>自分用</span>
      <button type="button" id="save-view">現在の条件を保存</button></div>
  </div>
  <p class="viewline" id="viewline"></p>
  <details class="filters" id="filters">
    <summary id="fsum"></summary>
    <div class="fgrid">
      <label>担当<select id="f-owner"></select></label>
      <label>工種<select id="f-kind"></select></label>
      <label>対応状況<select id="f-st"></select></label>
      <label class="chk"><input type="checkbox" id="f-unpaid">未入金あり</label>
      <label class="chk"><input type="checkbox" id="f-today">今日対応（期限超過か、期限が今日）</label>
    </div>
  </details>
  <ul class="chips" id="chips" aria-label="適用中の条件"></ul>
  <div class="bulk" id="bulk" role="region" aria-label="一括操作">
    <p class="picked" id="picked" role="status"></p>
    <div class="ops">
      <label>担当 <select id="assignee"></select></label>
      <button type="button" data-op="assign">担当を割り当て</button>
      <button type="button" data-op="extend">期限を 7 日延ばす</button>
      <button type="button" data-op="remove" class="danger">削除</button>
    </div>
  </div>
  <div class="result" id="result" role="status" hidden></div>
  <div class="tw" id="tw" role="region" aria-labelledby="cap" tabindex="0">
  <table id="t">
    <caption id="cap" tabindex="-1"></caption>
    <thead><tr>
      <th scope="col" class="c-sel"><input type="checkbox" id="all" aria-label="このページの案件をすべて選択"></th>
      <th scope="col" class="c-case">案件</th><th scope="col">対応状況</th><th scope="col">次の期限</th>
      <th scope="col" class="c-owner">担当</th><th scope="col" class="c-amount num">見積金額（円）</th><th scope="col" class="c-unpaid num">未入金（円）</th>
    </tr></thead>
    <tbody id="rows"></tbody>
  </table>
  </div>
  <div class="empty" id="empty" hidden></div>
  <nav class="pager" id="pager" aria-label="ページ送り">
    <button type="button" id="prev">前のページ</button><span id="pageno"></span><button type="button" id="next">次のページ</button>
  </nav>
</div>
<dialog id="dlg" aria-labelledby="dlg-h">
  <form method="dialog">
    <h2 id="dlg-h"></h2><div id="dlg-body"></div>
    <div class="acts"><button type="button" id="dlg-cancel">やめる</button><button type="submit" value="ok" id="dlg-ok"></button></div>
  </form>
</dialog>
```
