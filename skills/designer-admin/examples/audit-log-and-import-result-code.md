# 例: 監査ログと CSV 取り込みの結果（案件管理の操作の記録） — コード断片

`audit-log-and-import-result.md` から分けた「コード断片」の節。依頼・構成などの本体は [audit-log-and-import-result.md](audit-log-and-import-result.md) を見る。

## コード断片

1 ファイルの HTML。ブラウザーで開くとそのまま動く。外部のライブラリ・フォント・画像・計測は使わない。データの描画は `textContent` と要素の組み立てで行い、生のデータを `innerHTML` に入れない。ダークは `prefers-color-scheme` で切り替える。いまの時刻は 2026-11-16 09:05 に固定してある（`new Date()` を使わない）。CSV の読み取りは省き、読んだ後の行を配列で持つ。ページ右上の選択で権限を切り替えられる（URL の末尾に `#role=staff` でも）。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>こがね案件管理 操作の記録と CSV の取り込み</title>
<style>
:root {
  color-scheme: light dark;
  --bg: #f1f0ea; --surface: #fbfaf6; --head: #e7e6dc; --text: #25251e; --text-2: #52524a; --line: #76755f; --rule: #d2d1c4;
  --accent: #55631a; --on-accent: #ffffff; --over: #9b1c22; --over-bg: #f9e3e1; --done: #17604d; --done-bg: #dcefe8; --hold: #4f4f46; --hold-bg: #e6e5dc;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #171814; --surface: #1f201b; --head: #2a2b24; --text: #ecebe1; --text-2: #b9b8aa; --line: #98978a; --rule: #3a3b32;
    --accent: #b9c96b; --on-accent: #1a2005; --over: #ff9f98; --over-bg: #3d1f1e; --done: #86d6b8; --done-bg: #173128; --hold: #bdbcae; --hold-bg: #33332c;
  }
}
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text); font: 0.875rem/1.5 system-ui, "Hiragino Sans", "Yu Gothic", "Noto Sans JP", sans-serif; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
.page { max-width: 90rem; margin: 0 auto; padding: 0.75rem 1rem 2rem; }
h1 { margin: 0 0 0.5rem; font-size: 1.125rem; }
h2 { margin: 1.25rem 0 0.375rem; font-size: 1rem; }
h3 { margin: 0.75rem 0 0.25rem; font-size: 0.9375rem; }
p { margin: 0 0 0.5rem; }
button, select { font: inherit; color: inherit; min-height: 2rem; padding: 0.25rem 0.75rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; cursor: pointer; }
button.primary { background: var(--accent); color: var(--on-accent); border-color: var(--accent); font-weight: 700; }
button[aria-disabled="true"] { background: var(--head); color: var(--text-2); border-style: dashed; cursor: not-allowed; }
:focus-visible, [tabindex="-1"]:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.role { display: flex; flex-wrap: wrap; gap: 0.25rem 0.5rem; align-items: center; color: var(--text-2); margin-bottom: 0.5rem; }
.role select { min-width: 0; max-width: 100%; }
.sub { color: var(--text-2); }
.notice { padding: 0.5rem 0.75rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; }
.steps { display: flex; flex-wrap: wrap; gap: 0.25rem 1rem; margin: 0 0 0.5rem; padding: 0; list-style: none; }
.steps li { color: var(--text-2); }
.steps li[aria-current="step"] { color: var(--text); font-weight: 700; border-bottom: 2px solid var(--accent); }
.tiles { display: flex; flex-wrap: wrap; gap: 0.5rem; margin: 0.5rem 0; }
.tiles div { min-width: 7rem; padding: 0.375rem 0.75rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; }
.tiles dt { color: var(--text-2); font-size: 0.8125rem; } .tiles dd { margin: 0; font-size: 1.25rem; font-weight: 700; font-variant-numeric: tabular-nums; }
.mk-ok { color: var(--done); } .mk-ng { color: var(--over); } .mk-skip { color: var(--hold); }
.tw { position: relative; overflow-x: auto; }   /* 200% など表が収まらないときだけ、表の中で横に動く。焦点が入るのでキーボードで動かせる */
table { width: 100%; border-collapse: separate; border-spacing: 0; background: var(--surface); }
caption { padding: 0.375rem 0.5rem; text-align: left; font-weight: 700; }
th, td { padding: 0.375rem 0.625rem; text-align: left; vertical-align: top; border-bottom: 1px solid var(--rule); overflow-wrap: anywhere; }
thead th { background: var(--head); border-bottom: 1px solid var(--line); font-weight: 600; vertical-align: bottom; }
th[scope="row"] { font-weight: 400; }
.num { text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap; }
.nb, .imp .h-no { white-space: nowrap; font-variant-numeric: tabular-nums; }
.dash { color: var(--text-2); }
.badge { display: inline-flex; gap: 0.25rem; padding: 0 0.5rem; border: 1px solid currentColor; border-radius: 4px; white-space: nowrap; font-weight: 600; font-size: 0.8125rem; }
.b-ok { color: var(--done); background: var(--done-bg); } .b-ng { color: var(--over); background: var(--over-bg); } .b-skip { color: var(--hold); background: var(--hold-bg); }
.why { display: block; margin-top: 0.125rem; }
.acts { display: flex; flex-wrap: wrap; gap: 0.5rem; margin: 0.75rem 0; }
@media (max-width: 59.99rem) {
  .page { padding: 0.5rem 0.75rem 1.5rem; }
  .log thead { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }   /* 見出しは読み上げ用に残す */
  .log tr { display: grid; grid-template-columns: 1fr 1fr; border-bottom: 1px solid var(--rule); padding: 0.25rem 0; }
  .log td { display: block; border: 0; padding: 0.125rem 0.5rem; }
  .log td.k, .log td.w, .log td[data-l] { grid-column: 1 / -1; }
  .log td.k { white-space: normal; }
  .log td.k { order: 1; } .log td.w { order: 2; font-weight: 700; } .log td.p { order: 3; } .log td.q { order: 4; } .log td[data-l="前"] { order: 5; } .log td[data-l="後"] { order: 6; }
  .log td[data-l]::before { content: attr(data-l) "　"; color: var(--text-2); }
  .confirm .h-j { min-width: 11rem; }
  .confirm { min-width: 46rem; }   /* 9 列の確認の表だけ。5 列の失敗の表（.imp のみ）には付けない */   /* 列は隠さない。表は名前つきの容器 .tw の中で横に動く */
}
</style>
</head>
<body>
<div class="page">
  <h1>操作の記録と CSV の取り込み<small class="sub">　こがね案件管理（架空）。いまは 2026/11/16（月）09:05 として表示する</small></h1>
  <label class="role">権限（確認用）<select id="role"><option value="admin">管理者（柳瀬 結衣）</option><option value="staff">担当（三好 彩）</option></select></label>

  <h2 id="log-h">操作の記録（監査ログ）</h2>
  <div id="log"></div>

  <h2>CSV の取り込み</h2>
  <ol class="steps" id="steps"><li id="s1">1 ファイルを選ぶ（済）</li><li id="s2">2 内容を確認</li><li id="s3">3 結果</li></ol>
  <div id="imp"></div>
</div>
<script>
// 架空のデータ。いまの時刻と利用者は固定（new Date() を使わない）。CSV の読み取りは省き、読んだ後の行を配列で持つ
const NOW = '2026-11-16 09:05', ADMIN = '柳瀬 結衣', KINDS = ['水まわり', '外装', '内装', '建具'], WD = ['日', '月', '火', '水', '木', '金', '土'];
const $ = (id) => document.getElementById(id);
const el = (tag, cls, text) => { const e = document.createElement(tag); if (cls) e.className = cls; if (text !== undefined) e.textContent = text; return e; };
const p2 = (n) => String(n).padStart(2, '0'), yen = (n) => Number(n).toLocaleString('ja-JP');
const ymdw = (s) => { const [y, m, d] = s.slice(0, 10).split('-').map(Number); return y + '/' + p2(m) + '/' + p2(d) + '（' + WD[new Date(Date.UTC(y, m - 1, d)).getUTCDay()] + '）'; };
const minsAgo = (s) => Math.round((Date.parse(NOW.replace(' ', 'T') + 'Z') - Date.parse(s.replace(' ', 'T') + 'Z')) / 6e4);
const rel = (m) => m < 1 ? '今' : m < 60 ? m + ' 分前' : m < 1440 ? Math.floor(m / 60) + ' 時間前' : Math.floor(m / 1440) + ' 日前';
const none = () => { const f = document.createDocumentFragment(); f.append(el('span', 'dash', '-'), el('span', 'sr', 'なし')); return f; };
const blank = () => el('span', 'sr', '未設定');
const D = (s) => ({ d: s });
const LOG = [   // 新しい順。2026-11-02 から 11-16 までの抜粋。値: 文字列・数値（円）・{d} 日付・'' 未設定・null 存在しない
  ['2026-11-16 08:10', '受付', '2611-030', '案件を登録', null, '工種: 内装、担当: 未設定'],
  ['2026-11-15 10:30', '久保田 誠', '2611-025', '見積金額を変更', 1128000, 1176000],
  ['2026-11-14 09:05', '小野寺 隆', '2611-021', '入金済額を変更', 3120000, 6240000],
  ['2026-11-13 15:10', '三好 彩', '2611-003', '現地調査日を変更', D('2026-11-10'), D('2026-11-17')],
  ['2026-11-13 12:00', '柳瀬 結衣', '2610-061', '入金済額を変更', 0, 100000],
  ['2026-11-12 13:30', '久保田 誠', '2610-088', '完工予定日を変更', D('2026-11-20'), D('2026-11-25')],
  ['2026-11-10 17:45', '佐伯 和也', '2610-074', '完工予定日を変更', D('2026-11-27'), D('2026-12-04')],
  ['2026-11-10 14:20', '小野寺 隆', '2611-009', '工程を変更', '見積', '契約'],
  ['2026-11-09 16:20', '柳瀬 結衣', '2611-018', '見積金額を変更', 1150000, 1284000],
  ['2026-11-02 11:40', '佐伯 和也', '2610-097', 'メモを変更', '', '施主から着工日の再調整の連絡待ち']
];
function val(td, v) {
  if (v === null) td.append(none()); else if (v === '') td.append(blank());
  else td.append(typeof v === 'number' ? yen(v) + ' 円' : v.d ? ymdw(v.d) : v);
  return td;
}
function renderLog() {
  const box = $('log'); box.replaceChildren();
  if ($('role').value !== 'admin') {   // 権限なし: 理由・誰に頼むか・何が要るかを、画面の中に書く
    const n = el('div', 'notice'); n.append(el('p', null, 'この画面を見る権限がない。操作の記録を見られるのは管理者だけ。'), el('p', 'sub', '必要なときは、管理者（柳瀬 結衣）に頼む。'));
    box.append(n); return;
  }
  const last = LOG[0], iso = last[0].replace(' ', 'T') + ':00+09:00', top = el('p', 'sub'), t1 = el('time', null, ymdw(last[0]) + last[0].slice(11)), t2 = el('time', null, rel(minsAgo(last[0])));
  t1.dateTime = iso; t2.dateTime = iso; top.append('最後の操作: ', t1, '（', t2, '）、' + last[1]); box.append(top);
  const t = el('table', 'log'), cap = el('caption', null, '操作の記録（新しい順。日時は日本時間）'); t.append(cap);
  const hr = el('tr'); ['日時', '操作者', '案件', '操作', '前の値', '後の値'].forEach((h) => { const th = el('th', null, h); th.scope = 'col'; hr.append(th); });
  const th = el('thead'); th.append(hr); t.append(th);
  const tb = el('tbody');
  LOG.forEach((r) => {
    const tr = el('tr'), at = el('td', 'nb k'), tm = el('time', null, ymdw(r[0]) + r[0].slice(11)); tm.dateTime = r[0].replace(' ', 'T') + ':00+09:00'; at.append(tm);
    const no = el('td', 'nb q', r[2]), who = el('td', 'p', r[1]), act = el('td', 'w', r[3]);
    const b = val(el('td'), r[4]), a = val(el('td'), r[5]); b.dataset.l = '前'; a.dataset.l = '後';
    tr.append(at, who, no, act, b, a); tb.append(tr);
  });
  t.append(tb); box.append(tw(t, '操作の記録'));
}

// 取り込み: [行, 案件番号, 顧客, 工事名, 工種, 担当, 受付日, 見積金額（ファイルの文字）]
const EXIST = { '2611-018': ['松尾 恵子 様', 'キッチンの入れ替え（壁付けから対面へ）', '水まわり', '柳瀬 結衣', '2026/11/02', '1284000'], '2610-088': ['森下 義雄 様', '洗面台の交換', '水まわり', '久保田 誠', '2026/10/20', '98000'] };
const AMOUNT_MAX = 100000000;   // 本 skill の目安（置いた前提）: 見積金額は 1 億円未満
const FIELDS = ['顧客', '工事名', '工種', '担当', '受付日', '見積金額'];
const FILE1 = [
  [2, '2611-031', '近藤 典子 様', '勝手口ドアの交換', '建具', '三好 彩', '2026/11/16', '218,000'],
  [3, '2611-032', '有限会社 白樺工務店 様', '事務所の床の張り替え', '内装', '久保田 誠', '2026/11/16', '640,000'],
  [4, '2611-018', '松尾 恵子 様', 'キッチンの入れ替え（壁付けから対面へ）', '水まわり', '柳瀬 結衣', '2026/11/02', '1,248,000'],
  [5, '2611-033', '北川 和子 様', '浴室の水栓の交換', '水まわり', '佐伯 和也', '令和 8 年 11 月 2 日', '86,000'],
  [6, '2611-034', '松田 久美 様', '玄関の手すりの取り付け', '建具', '三好 彩', '2026-11-02', '54,000'],
  [7, '2611-035', '株式会社 双葉不動産 管理課 ご担当者様', '空室 3 戸の原状回復', '内装', '小野寺 隆', '2026/11/10', '1,200,000円'],
  [8, '2611-036', '谷 正樹 様', '', '外装', '佐伯 和也', '2026/11/12', '330,000'],
  [9, '2611-037', '内山 里奈 様', 'カーポートの屋根の張り替え', '外装', '久保田 誠', '2026/11/12', '770,000'],
  [10, '2610-088', '森下 義雄 様', '洗面台の交換', '水まわり', '久保田 誠', '2026/10/20', '98,000'],
  [11, '2611-038', '森本 敏 様', '勝手口の段差解消', '外装', '', '2026/11/13', '150,000'],
  [12, '2611-039', '河野 美紀 様', '窓ガラスの交換', '建具', '三好 彩', '2026/11/13', '128,000'],
  [13, '2611-040', '平山 勝己 様', '給湯器の交換', '水まわり', '佐伯 和也', '2026/11/13', '396,000']
];
const FILE2 = [   // 直した CSV（見本）。登録済みの 2611-018 は CSV から外し、案件の編集画面で直す
  [2, '2611-033', '北川 和子 様', '浴室の水栓の交換', '水まわり', '佐伯 和也', '2026/11/02', '86,000'],
  [3, '2611-034', '松田 久美 様', '玄関の手すりの取り付け', '建具', '三好 彩', '2026/11/02', '54,000'],
  [4, '2611-035', '株式会社 双葉不動産 管理課 ご担当者様', '空室 3 戸の原状回復', '内装', '小野寺 隆', '2026/11/10', '1,200,000'],
  [5, '2611-036', '谷 正樹 様', '外壁の部分補修', '外装', '佐伯 和也', '2026/11/12', '330,000']
];
function check(r) {   // 判定。失敗は {item, why}
  const [, no, cu, ti, ki, ow, re, am] = r, ex = EXIST[no];
  if (!/^\d{4}-\d{3}$/.test(no)) return { s: 'ng', item: '案件番号', why: '2611-018 の形で書く' };
  if (!ti) return { s: 'ng', item: '工事名', why: '空にできない。必ず書く' };
  const inj = [['顧客', cu], ['工事名', ti], ['担当', ow]].find(([, v]) => /^[=+\-@\t\r]/.test(v));   // CSV の式注入
  if (inj) return { s: 'ng', item: inj[0], why: '先頭が = + - @ の値は式として読まれるため受け付けない。記号を外して書く' };
  const pre = [['顧客', cu], ['工事名', ti], ['担当', ow]].find(([, v]) => /^'[=+\-@\t\r]/.test(v));   // 書き出しで付けた ' の消し忘れ
  if (pre) return { s: 'ng', item: pre[0], why: '先頭の \' を外してください。\' の次の記号も外して書く' };
  if (!KINDS.includes(ki)) return { s: 'ng', item: '工種', why: '水まわり・外装・内装・建具のどれかで書く' };
  if (!/^\d{4}\/\d{2}\/\d{2}$/.test(re)) return { s: 'ng', item: '受付日', why: '2026/11/02 の形で書く。和暦とハイフン区切りは受け付けない' };
  const [yy, mm, dd] = re.split('/').map(Number), dt = new Date(Date.UTC(yy, mm - 1, dd));   // 組み直して一致を見る。うるう年も判る
  if (dt.getUTCFullYear() !== yy || dt.getUTCMonth() !== mm - 1 || dt.getUTCDate() !== dd) return { s: 'ng', item: '受付日', why: '実在しない日付。年月日を確かめて、2026/11/02 の形で書く' };
  if (!/^(\d+|\d{1,3}(,\d{3})+)$/.test(am)) return { s: 'ng', item: '見積金額', why: '数字だけで書く。区切るなら 3 桁ごとのカンマ（1,200,000）。単位の「円」は付けない' };
  const yenN = Number(am.replaceAll(',', ''));   // 正規化した整数
  if (yenN < 1 || yenN >= AMOUNT_MAX) return { s: 'ng', item: '見積金額', why: '1 円以上 1 億円未満で書く。桁を確かめる' };
  if (ex) {
    const now = [cu, ti, ki, ow, re, am.replaceAll(',', '')], i = now.findIndex((v, k) => v !== ex[k]);
    return i < 0 ? { s: 'skip', why: '登録済みで内容が同じ' } : { s: 'ng', item: '案件番号', why: '登録済みで、' + FIELDS[i] + 'が違う（登録済み ' + (i === 5 ? yen(ex[i]) : ex[i]) + '、ファイル ' + (i === 5 ? yen(now[i]) : now[i]) + '）。CSV では上書きしない' };
  }
  return { s: 'ok' };
}
let file = FILE1, step = 'confirm', result = null;
const canRun = () => $('role').value === 'admin';
const MARK = { ok: ['✓', '取り込める'], ng: ['▲', '直す'], skip: ['＝', '既存と同じ'] };
function badge(s, text) { const b = el('span', 'badge b-' + s), m = el('span', null, MARK[s][0]); m.setAttribute('aria-hidden', 'true'); b.append(m, el('span', null, text || MARK[s][1])); return b; }
function tiles(items) { const dl = el('dl', 'tiles'); items.forEach(([s, label, n]) => { const d = el('div'), dt = el('dt'), m = el('span', 'mk-' + s, MARK[s][0] + ' '); m.setAttribute('aria-hidden', 'true'); dt.append(m, label); d.append(dt, el('dd', null, n + ' 件')); dl.append(d); }); return dl; }
function setStep(n) {
  ['s1', 's2', 's3'].forEach((id, i) => { const li = $(id); i + 1 === n ? li.setAttribute('aria-current', 'step') : li.removeAttribute('aria-current'); });
  $('s1').textContent = n > 1 ? '1 ファイルを選ぶ（済）' : '1 ファイルを選ぶ';
}
function tw(t, label) { const w = el('div', 'tw'); w.setAttribute('role', 'region'); w.setAttribute('aria-label', label); w.tabIndex = 0; w.append(t); return w; }   // 表の容器。収まらないときだけ中で横に動く
const heading = (t) => { const h = el('h3', null, t); h.tabIndex = -1; return h; };

function renderConfirm() {
  setStep(2); const box = $('imp'); box.replaceChildren();
  const res = file.map((r) => ({ r, c: check(r) })), n = (s) => res.filter((x) => x.c.s === s).length;
  const h = heading('内容の確認'); box.append(h, el('p', 'sub', (file === FILE1 ? 'anken_2611_import.csv' : 'anken_2611_import_fixed.csv') + ' を読んだ。' + file.length + ' 行（見出しの行を除く）。'));
  box.append(tiles([['ok', '取り込める', n('ok')], ['ng', '直す', n('ng')], ['skip', '既存と同じ', n('skip')]]));
  const t = el('table', 'imp confirm'); t.append(el('caption', null, '取り込み後の状態（ファイルの行ごとの判定）'));
  const hr = el('tr'); [['行', 'h-ln num'], ['判定', 'h-j'], ['案件番号', 'h-no'], ['顧客', 'h-cu'], ['工事名', 'h-ti'], ['工種', 'h-ki'], ['担当', 'h-ow'], ['受付日', 'h-re'], ['見積金額（円）', 'h-am num']].forEach(([x, c]) => { const th = el('th', c, x); th.scope = 'col'; hr.append(th); });
  const thd = el('thead'); thd.append(hr); t.append(thd); const tb = el('tbody');
  res.forEach(({ r, c }) => {
    const tr = el('tr'), ln = el('td', 'num', String(r[0])), j = el('td', 'h-j'); j.append(badge(c.s));
    if (c.why) j.append(el('span', 'why', (c.item ? c.item + ': ' : '') + c.why));
    const cells = r.slice(1, 7).map((v, i) => { const td = el('td', 'h-' + ['no', 'cu', 'ti', 'ki', 'ow', 're'][i]); v === '' ? td.append(el('span', 'sr', '未設定')) : td.append(v); return td; });
    const am = el('td', 'h-am num', r[7]); tr.append(ln, j, ...cells, am); tb.append(tr);
  });
  t.append(tb); box.append(tw(t, '取り込み後の状態'));
  const acts = el('div', 'acts'), go = el('button', 'primary', n('ok') + ' 件を取り込む'); go.type = 'button';
  const stop = el('button', null, 'やめる'); stop.type = 'button';
  const why = el('p', 'sub'); why.id = 'why';
  if (!canRun()) { go.setAttribute('aria-disabled', 'true'); go.setAttribute('aria-describedby', 'why'); why.textContent = '取り込みを実行できるのは管理者だけ。いまの権限は担当で、確認までできる。実行は管理者に頼む。'; }
  else why.textContent = n('ng') ? '直す ' + n('ng') + ' 行は取り込まない。実行すると前の画面へは戻れない。直す行は、結果の画面で一覧にして、直した CSV で取り込み直せる。' : '実行すると前の画面へは戻れない。';
  go.addEventListener('click', () => { if (canRun()) run(res); });
  stop.addEventListener('click', renderStopped);
  acts.append(go, stop); box.append(why, acts);
}
function renderStopped() {   // やめた後: 手順を 1 に戻し、焦点を見出しへ移し、選び直す入口を残す
  step = 'start'; setStep(1); const box = $('imp'); box.replaceChildren();
  const h = heading('取り込みをやめた'), again = el('button', 'primary', 'ファイルを選び直す'), acts = el('div', 'acts'); again.type = 'button';
  again.addEventListener('click', () => { step = 'confirm'; renderConfirm(); $('imp').querySelector('h3').focus(); });   // 見本: 選び直したものとして、同じファイルを確認し直す
  acts.append(again); box.append(h, el('p', null, '案件は何も変わっていない。'), acts); h.focus();
}
function run(res) {
  const ok = res.filter((x) => x.c.s === 'ok');
  if (ok.length) LOG.unshift(['2026-11-16 09:05', ADMIN, ok[0].r[1] + ' ほか', '案件を一括登録（CSV）', null, ok.length + ' 件']);
  result = { res, at: '2026-11-16 09:05' }; step = 'result'; renderLog(); renderResult();
}
const safe = (v) => /^[=+\-@\t\r]/.test(String(v)) ? "'" + v : String(v);   // 式として評価されないよう、先頭に ' を付ける
function csvLine(a) { return a.map((v) => '"' + safe(v).replaceAll('"', '""') + '"').join(','); }
function renderResult() {
  setStep(3); const box = $('imp'); box.replaceChildren();
  const { res } = result, by = (s) => res.filter((x) => x.c.s === s), ng = by('ng');
  box.append(heading('取り込みの結果'), el('p', 'sub', ymdw(result.at) + result.at.slice(11) + ' に ' + ADMIN + ' が実行した。' + res.length + ' 行のうち、次のとおり。'));
  box.append(tiles([['ok', '成功', by('ok').length], ['ng', '失敗', ng.length], ['skip', 'スキップ', by('skip').length]]));
  by('skip').forEach(({ r, c }) => box.append(el('p', null, '＝ スキップ: 行 ' + r[0] + '（' + r[1] + '）。' + c.why + '。')));
  if (ng.length) {
    const t = el('table', 'imp'); t.append(el('caption', null, '処理できなかった行（' + ng.length + ' 件。行はファイルの行番号）'));
    const hr = el('tr'); [['行', 'num'], ['案件番号', ''], ['項目', ''], ['ファイルの値', ''], ['直し方', '']].forEach(([x, c]) => { const th = el('th', c, x); th.scope = 'col'; hr.append(th); });
    const thd = el('thead'); thd.append(hr); t.append(thd); const tb = el('tbody');
    ng.forEach(({ r, c }) => { const tr = el('tr'), idx = { '案件番号': 1, '顧客': 2, '工事名': 3, '工種': 4, '担当': 5, '受付日': 6, '見積金額': 7 }[c.item], v = r[idx]; const tv = el('td'); v ? tv.append(v) : tv.append(el('span', 'sr', '未設定')); tr.append(el('td', 'num', String(r[0])), el('td', 'nb', r[1]), el('td', null, c.item), tv, el('td', null, c.why)); tb.append(tr); });
    t.append(tb); box.append(tw(t, '処理できなかった行'));
  } else box.append(el('p', null, '処理できなかった行は無い。'));
  const acts = el('div', 'acts');
  if (ng.length) {
    const dl = el('button', null, '処理できなかった ' + ng.length + ' 行を CSV で保存'); dl.type = 'button';
    dl.addEventListener('click', () => {
      const body = [csvLine(['案件番号', '顧客', '工事名', '工種', '担当', '受付日', '見積金額', '失敗の理由'])].concat(ng.map(({ r, c }) => csvLine(r.slice(1).concat(c.item + ': ' + c.why)))).join('\r\n');
      const a = el('a'); a.href = URL.createObjectURL(new Blob(['\uFEFF' + body], { type: 'text/csv' })); a.download = 'anken_import_errors.csv'; a.click(); URL.revokeObjectURL(a.href);
    });
    const again = el('button', 'primary', '直した CSV で取り込み直す'); again.type = 'button';
    again.addEventListener('click', () => { file = FILE2; step = 'confirm'; renderConfirm(); $('imp').querySelector('h3').focus(); });
    acts.append(again, dl); box.append(el('p', 'sub', '保存した CSV の最後の列「失敗の理由」は、取り込み直すときに読み飛ばす。この見本では、直した CSV を読む代わりに、直した 4 行を読む。'));
  }
  box.append(acts); box.querySelector('h3').focus();
}
$('role').addEventListener('change', () => { renderLog(); if (step === 'confirm') renderConfirm(); });
const mr = /role=(\w+)/.exec(location.hash); if (mr) $('role').value = mr[1];
renderLog(); renderConfirm();
</script>
</body>
</html>
```

- 表は `table`・`caption`・`th scope` で組む。幅が狭いときの 2 段の並びは、`tr` を `display: grid` にして、見出し行は視覚的に隠す（読み上げには残す）。表の構造が支援技術に保たれるかは未確認
- 新しい機能と、非対応のときの姿（対応状況は本 skill で照合していない）: `clip-path`（読み上げ専用の文字を隠す）、`Blob` と `URL.createObjectURL`（保存の動作。非対応なら保存できない）、`replaceAll`・`replaceChildren`。`oklch()` などの新しい色の指定は使わない
- 動きは使わない（`prefers-reduced-motion` の分岐は要らない）
- UI ライブラリの表の部品を使う場合は、先に `../references/library-defaults.md` の「既定値の台帳」の 10（並べ替え・支援技術）ほか、日付の書式に関わる項目を確かめる。見た目やコードは写さない
