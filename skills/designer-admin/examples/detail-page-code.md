# 例: 詳細画面の組み直し（案件の詳細） — コード断片

`detail-page.md` から分けた「コード断片」の節。依頼・構成などの本体は [detail-page.md](detail-page.md) を見る。

## コード断片

1 ファイルの HTML。ブラウザーで開くとそのまま動く。外部のライブラリ・フォント・画像・計測は使わない。データの描画は `textContent` と要素の組み立てで行い、生のデータを `innerHTML` に入れない。ダークは `prefers-color-scheme` で切り替える。URL の末尾に `#long=1`（長い顧客名・工事名）、`#memo=none`（メモが空）を付けると、状態を変えて見られる。「今日」は 2026-11-16 に固定してある。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>こがね案件管理 案件の詳細</title>
<style>
:root {
  color-scheme: light dark;
  --bg: #f1f0ea; --surface: #fbfaf6; --sel: #e4e9c6; --text: #25251e; --text-2: #52524a;
  --line: #76755f; --rule: #d2d1c4; --accent: #55631a; --on-accent: #ffffff;
  --over: #9b1c22; --over-bg: #f9e3e1; --act: #7a4a00; --act-bg: #f8e8c6;
  --prog: #234f7d; --prog-bg: #dfeaf6; --done: #17604d; --done-bg: #dcefe8;
  --hold: #4f4f46; --hold-bg: #e6e5dc;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #171814; --surface: #1f201b; --sel: #2f3718; --text: #ecebe1; --text-2: #b9b8aa;
    --line: #98978a; --rule: #3a3b32; --accent: #b9c96b; --on-accent: #1a2005;
    --over: #ff9f98; --over-bg: #3d1f1e; --act: #f2bf63; --act-bg: #392a0c;
    --prog: #9cc4f0; --prog-bg: #1b2b3e; --done: #86d6b8; --done-bg: #173128;
    --hold: #bdbcae; --hold-bg: #33332c;
  }
}
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text);
  font: 0.875rem/1.5 system-ui, "Hiragino Sans", "Yu Gothic", "Noto Sans JP", sans-serif; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
[hidden] { display: none !important; }
.page { max-width: 80rem; margin: 0 auto; padding: 0.75rem 1rem 2rem; }
.sheet { padding: 1rem 1.25rem 1.5rem; background: var(--surface); border: 1px solid var(--rule); }
h1, h2, p, dl, dd, ol, ul { margin: 0; }
button { font: inherit; color: inherit; min-height: 2rem; padding: 0.25rem 0.75rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; cursor: pointer; }
button.primary { background: var(--accent); color: var(--on-accent); border-color: var(--accent); font-weight: 700; }
button.link { min-height: 0; padding: 0; border: 0; background: none; color: var(--accent); text-decoration: underline; text-underline-offset: 3px; text-align: left; }
a { color: var(--accent); text-underline-offset: 3px; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.muted { color: var(--text-2); font-size: 0.8125rem; }

/* 見出しの要約: 名前・状態・いま要る判断の材料・主な操作 */
.head { display: flex; flex-wrap: wrap; align-items: baseline; gap: 0.25rem 0.75rem; }
h1 { font-size: 1.25rem; line-height: 1.4; min-width: 0; overflow-wrap: anywhere; }
h1 .no { color: var(--accent); font-variant-numeric: tabular-nums; }
h1 .title { display: block; color: var(--text-2); font-size: 0.9375rem; font-weight: 400; }
.st { display: inline-flex; gap: 0.25rem; padding: 0 0.5rem; border: 1px solid currentColor; border-radius: 4px; white-space: nowrap; font-weight: 600; font-size: 0.8125rem; }
.st-over { color: var(--over); background: var(--over-bg); } .st-act { color: var(--act); background: var(--act-bg); }
.st-prog { color: var(--prog); background: var(--prog-bg); } .st-done { color: var(--done); background: var(--done-bg); }
.st-hold { color: var(--hold); background: var(--hold-bg); }
.sum { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 11rem), 1fr)); gap: 0.5rem 1.5rem; margin-top: 0.75rem; }
.sum dt, .kv dt { color: var(--text-2); font-size: 0.8125rem; }
.sum dd { font-variant-numeric: tabular-nums; overflow-wrap: anywhere; }
.sum .big { font-size: 1.5rem; font-weight: 700; line-height: 1.3; }
.actions { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 0.75rem; }
#msg { min-height: 1.5rem; margin-top: 0.25rem; color: var(--text-2); }

/* いま要る注意（メモ）。節の中で唯一、地と枠を持つ。状態の色（要対応）は使わず、アクセントの枠と --sel の地にする */
.memo { margin-top: 0.75rem; padding: 0.75rem 1rem; background: var(--sel); border: 1px solid var(--accent); border-left-width: 4px; }
.memo h2 { margin: 0; padding: 0; border: 0; color: var(--text); font-size: 0.8125rem; }
.memo .body { margin: 0.25rem 0; font-size: 1.0625rem; font-weight: 600; overflow-wrap: anywhere; }
.memo .meta { margin-bottom: 0.5rem; color: var(--text); font-size: 0.8125rem; }
.memo form { margin-top: 0.5rem; } .memo textarea { display: block; width: 100%; min-height: 4.5rem; margin-bottom: 0.5rem; padding: 0.375rem; font: inherit; color: var(--text); background: var(--surface); border: 1px solid var(--line); }
.memo form button + button { margin-left: 0.5rem; }

/* 作業の順の節。DOM の順がそのまま狭い幅の順 */
.cols { display: grid; grid-template-columns: minmax(0, 1fr); gap: 1.25rem 2rem; margin-top: 1.25rem; }
section > h2 { margin-bottom: 0.5rem; padding-bottom: 0.25rem; border-bottom: 1px solid var(--rule); font-size: 1rem; }
.rest { margin-top: 1.25rem; }
.kv { display: grid; grid-template-columns: minmax(4.5rem, max-content) minmax(0, 1fr); gap: 0.375rem 1rem; }
.kv dd { overflow-wrap: anywhere; }
.kv .num { text-align: right; font-variant-numeric: tabular-nums; }
.docs { list-style: none; padding: 0; } .docs li { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 0.125rem 1rem; padding: 0.25rem 0; border-bottom: 1px solid var(--rule); }
.docs .at { color: var(--text-2); white-space: nowrap; font-variant-numeric: tabular-nums; }
.tl { list-style: none; padding: 0; } .tl li { display: grid; grid-template-columns: 8rem minmax(0, 1fr); gap: 0 0.75rem; word-break: auto-phrase; padding: 0.25rem 0; border-bottom: 1px solid var(--rule); }
.nw { white-space: nowrap; }
.tl time { color: var(--text-2); white-space: nowrap; font-variant-numeric: tabular-nums; } .tl .who { color: var(--text-2); }
.danger { margin-top: 1.5rem; padding-top: 0.75rem; border-top: 1px solid var(--rule); }
.danger button { color: var(--over); border-color: var(--over); font-weight: 600; }
@media (min-width: 60rem) { .cols { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
@media (max-width: 22rem) { .tl li { grid-template-columns: minmax(0, 1fr); } .tl time { white-space: normal; } }
</style>
</head>
<body>
<div class="page"><div class="sheet">
  <header>
    <div class="head">
      <h1><span class="no" id="no"></span> <span id="cust"></span><span class="title" id="title"></span></h1>
      <span id="badge"></span>
    </div>
    <dl class="sum" aria-label="いま要る判断の材料">
      <div><dt>次の期限</dt><dd id="due"></dd></div>
      <div><dt>担当</dt><dd id="owner"></dd></div>
      <div><dt>未入金（円）</dt><dd class="big" id="unpaid"></dd></div>
    </dl>
    <div class="actions">
      <button type="button" class="primary" data-act="日程を変更">日程を変更</button>
      <button type="button" data-act="入金を記録">入金を記録</button>
      <button type="button" data-act="案件を編集">案件を編集</button>
    </div>
    <p id="msg" role="status"></p>
  </header>

  <section class="memo" aria-labelledby="memo-h">
    <h2 id="memo-h">メモ（いま要る注意）</h2>
    <p class="body" id="memo-body"></p>
    <p class="meta" id="memo-meta"></p>
    <button type="button" id="memo-edit">メモを更新</button>
    <form id="memo-form" hidden>
      <label class="sr" for="memo-in">メモの内容</label>
      <textarea id="memo-in"></textarea>
      <button type="submit" class="primary">保存</button><button type="button" id="memo-cancel">やめる</button>
    </form>
  </section>

  <div class="cols">
    <section aria-labelledby="h-contact"><h2 id="h-contact">連絡先と現場</h2><dl class="kv" id="contact"></dl></section>
    <section aria-labelledby="h-money"><h2 id="h-money">金額</h2><dl class="kv" id="money"></dl></section>
    <section aria-labelledby="h-work"><h2 id="h-work">工事の内容</h2><dl class="kv" id="work"></dl></section>
  </div>

  <section class="rest" aria-labelledby="h-docs"><h2 id="h-docs">書類</h2><ul class="docs" id="docs"></ul></section>
  <section class="rest" aria-labelledby="h-hist"><h2 id="h-hist">履歴</h2><p class="muted" id="hist-sum"></p><ol class="tl" id="hist"></ol></section>
  <div class="danger"><button type="button" data-act="案件を削除"><span aria-hidden="true">✕ </span>案件を削除</button></div>
</div></div>

<script>
// 架空のデータ。今日と「いま」は固定にして、描画のたびに見え方が変わらないようにする
const TODAY = '2026-11-16', NOW = '2026-11-16 09:05', ME = '佐伯 和也';
const LONG = location.hash.includes('long=1');   // 確認用: #long=1 で長い名前に差し替える
const C = {
  no: '2610-097', customer: LONG ? '株式会社 北山ハウジングサービス 賃貸管理部 ご担当者様' : '田所 勝 様',
  title: LONG ? '外壁塗装と屋上防水の同時工事（全 12 棟のうち第 3 期の 4 棟、足場は 2 期の仮設を再利用）' : '浴室の改修',
  owner: '佐伯 和也', stage: '契約', kind: '水まわり', tel: '000-0000-0003', address: '〇〇市柳町 1 丁目',
  due: '2026-11-11', dueKind: '着工の予定', end: null, amount: 1960000, paid: 588000,
  memo: location.hash.includes('memo=none') ? '' : '施主から着工日の再調整の連絡待ち', memoAt: '2026-11-02 11:40', memoBy: '佐伯 和也'
};
const HIST = [   // 新しい順。更新者の記録があるのはメモを変更した 1 件だけ
  { at: '2026-11-02 11:40', text: 'メモを変更', by: '佐伯 和也' }, { at: '2026-10-31', text: '入金済額を変更（0 円から 588,000 円）' },
  { at: '2026-10-29', text: '工程を変更（見積から契約）' }, { at: '2026-10-22', text: '見積金額を変更（未設定から 1,960,000 円）' },
  { at: '2026-10-15', text: '工程を変更（受付から現地調査）' }, { at: '2026-10-12', text: '案件を登録' }
];
const DOCS = [
  ['打合せ記録（電話）', '2026-11-02'], ['工程表', '2026-10-29'], ['契約書', '2026-10-29'],
  ['見積書', '2026-10-22'], ['図面（浴室の平面）', '2026-10-15'], ['現地調査の写真（12 枚）', '2026-10-15']
];
const MAX_PREVIEW = 5;

const dn = (s) => { const [y, m, d] = s.slice(0, 10).split('-').map(Number); return Math.round(Date.UTC(y, m - 1, d) / 86400000); };
const ymd = (s) => s.slice(0, 10).replaceAll('-', '/');
const yen = (n) => n.toLocaleString('ja-JP');
const $ = (id) => document.getElementById(id);
const el = (tag, cls, text) => { const e = document.createElement(tag); if (cls) e.className = cls; if (text !== undefined) e.textContent = text; return e; };
const timeEl = (iso, label) => { const t = el('time', null, label); t.dateTime = iso; return t; };
const blank = () => el('span', 'sr', '未設定');                       // 未設定は空欄（読み上げは「未設定」）
const none = () => { const f = document.createDocumentFragment(); f.append(el('span', 'muted', '-'), el('span', 'sr', 'なし')); return f; };   // 存在しない項目

function stateOf(r) {
  const diff = r.due ? dn(r.due) - dn(TODAY) : null;
  if (r.stage === '完了') return ['done', '✓', '完了', diff];
  if (r.stage === '保留') return ['hold', '‖', '保留', diff];
  if (diff !== null && diff < 0) return ['over', '▲', '期限超過', diff];
  if (diff !== null && diff <= 2) return ['act', '◆', '要対応', diff];
  return ['prog', '●', '進行中', diff];
}
function kv(dl, rows) {
  dl.replaceChildren();
  rows.forEach(([k, v, cls]) => { const dd = el('dd', cls); dd.append(v); dl.append(el('dt', null, k), dd); });
}
function renderHead() {
  const [key, mark, label, diff] = stateOf(C);
  $('no').textContent = C.no; $('cust').textContent = C.customer; $('title').textContent = C.title;
  const b = el('span', 'st st-' + key); const m = el('span', null, mark); m.setAttribute('aria-hidden', 'true'); b.append(m, el('span', null, label));
  $('badge').replaceChildren(b);
  const due = $('due'); due.replaceChildren(timeEl(C.due, ymd(C.due)), document.createTextNode('（' + C.dueKind + '）'));
  due.append(el('div', 'muted', diff < 0 ? (-diff) + ' 日超過' : diff === 0 ? '今日' : 'あと ' + diff + ' 日'));
  $('owner').textContent = C.owner;
  $('unpaid').textContent = yen(C.amount - C.paid);
}
function renderMemo() {
  $('memo-body').textContent = C.memo || 'メモはまだ無い。';
  $('memo-meta').textContent = C.memo ? '更新 ' + C.memoAt.replaceAll('-', '/') + '（' + C.memoBy + '）' : '';
  $('memo-edit').textContent = C.memo ? 'メモを更新' : 'メモを書く';
}
function renderSections() {
  const tel = el('a', null, C.tel); tel.href = 'tel:' + C.tel.replace(/[^0-9+\-()]/g, '');
  kv($('contact'), [['電話番号', tel], ['住所', C.address]]);
  kv($('money'), [['見積金額（円）', yen(C.amount), 'num'], ['入金済み（円）', yen(C.paid), 'num']]);
  kv($('work'), [['工種', C.kind], ['工程', C.stage], ['完工予定日', C.end ? ymd(C.end) : blank()]]);
}
function renderDocs() {
  const ul = $('docs'); ul.replaceChildren();
  DOCS.slice(0, MAX_PREVIEW).forEach(([n, at]) => {
    const li = el('li'); const b = el('button', 'link', n); b.type = 'button'; b.dataset.act = n + ' を開く';
    li.append(b, timeEl(at, ymd(at))); li.lastChild.className = 'at'; ul.append(li);
  });
  if (DOCS.length > MAX_PREVIEW) {
    const li = el('li'); const b = el('button', 'link', 'すべての書類（' + DOCS.length + ' 件）'); b.type = 'button'; b.dataset.act = '書類の一覧を開く'; li.append(b); ul.append(li);
  }
}
function renderHist() {
  const ol = $('hist'); ol.replaceChildren();
  HIST.forEach((h) => {   // 金額と「円」は割らない（nw）
    const li = el('li'); const iso = h.at.length > 10 ? h.at.replace(' ', 'T') + ':00+09:00' : h.at;
    const text = el('span'); text.append(...h.text.split(/(\d[\d,]*\s円)/).map((s, i) => i % 2 ? el('span', 'nw', s) : s)); if (h.by) text.append(el('span', 'who', '（' + h.by + '）'));
    li.append(timeEl(iso, h.at.replaceAll('-', '/')), text); ol.append(li);
  });
  const last = HIST[0].at; const days = dn(TODAY) - dn(last);
  $('hist-sum').textContent = HIST.length + ' 件。最後の更新は' + (days === 0 ? '今日' : ' ' + days + ' 日前') + '。新しい順。';
}
document.addEventListener('click', (e) => { const b = e.target.closest('[data-act]'); if (b) $('msg').textContent = '「' + b.dataset.act + '」は、この例では実行しない。'; });
$('memo-edit').addEventListener('click', () => { $('memo-in').value = C.memo; $('memo-form').hidden = false; $('memo-edit').hidden = true; $('memo-in').focus(); });
function closeForm() { $('memo-form').hidden = true; $('memo-edit').hidden = false; $('memo-edit').focus(); }
$('memo-cancel').addEventListener('click', closeForm);
$('memo-form').addEventListener('submit', (e) => {
  e.preventDefault();
  C.memo = $('memo-in').value.trim(); C.memoAt = NOW; C.memoBy = ME;
  HIST.unshift({ at: NOW, text: 'メモを変更', by: ME });   // 保存すると、履歴へ 1 件足す。現在値のメモは 1 か所だけ
  renderMemo(); renderHist(); closeForm(); $('msg').textContent = 'メモを更新した。履歴へ追加した。';
});
renderHead(); renderMemo(); renderSections(); renderDocs(); renderHist();
</script>
</body>
</html>
```

- 節は `section` と `h2`、値は `dl`。履歴は `ol`。期限・書類・履歴の日付は `time`（時刻のある履歴の `datetime` に日本時間のオフセット `+09:00` を付けた。日本時間は置いた前提）。メモの下の更新の行は文字だけ
- 絶対の日時は画面に文字で出し、ホバーの `title` に頼らない（S086）
- 状態の印と削除の「✕」は `aria-hidden`。メモを保存すると、`role="status"` の領域に結果を出す。スクリーンリーダーで実際にどう読まれるかは未検証
- 新しい機能と、非対応のときの姿（対応状況は本 skill で照合していない）: `clip-path`（読み上げ専用の文字を隠す）、`minmax(min(100%, 11rem), 1fr)`（古いブラウザーでは 1 列）、`word-break: auto-phrase`（履歴の折り返し位置。非対応のブラウザーでは、語の途中で折れうる）、JavaScript の `replaceAll`・`replaceChildren`。新しい色の指定（`oklch()` など）は使わない。動きは使わない（`prefers-reduced-motion` の分岐は要らない）
- `hidden` 属性で出し入れする要素は、CSS の `display` の指定に負けないよう、全体の規則 `[hidden] { display: none !important; }` で隠す（`display: grid` や `display: flex` を持つ要素は、この規則が無いと `hidden` を付けても隠れない）
- UI ライブラリの詳細の部品を使う場合は、先に `../references/library-defaults.md` の「既定値の台帳」の 12（詳細画面）を確かめる。見た目やコードは写さず、見出しの要約・節の順・重複の除去を先に決める
