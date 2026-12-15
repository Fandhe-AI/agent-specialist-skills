# 例: DB の列を並べた一覧の作り直し（案件管理の一覧） — コード断片

`list-from-db-columns.md` から分けた「コード断片」の節。依頼・構成などの本体は [list-from-db-columns.md](list-from-db-columns.md) を見る。

## コード断片

1 ファイルの HTML。ブラウザーで開くとそのまま動く。外部のライブラリ・フォント・画像・計測は使わない。データの描画は `textContent` と要素の組み立てで行い、生のデータを `innerHTML` に入れない。ダークは `prefers-color-scheme` で切り替える。URL の末尾に `#rows=1` や `#rows=0` を付けると、件数を変えて見られる。「今日」は 2026-11-16 に固定してある（`new Date()` を使わない）。60rem 未満では、担当の列を隠し、案件の列の 2 行目に担当を出す。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>こがね案件管理 案件一覧</title>
<style>
:root {
  color-scheme: light dark;
  --bg: #f1f0ea; --surface: #fbfaf6; --head: #e7e6dc; --hover: #f0efe6; --sel: #e4e9c6; --cur: #d8dfae;
  --text: #25251e; --text-2: #52524a; --line: #76755f; --rule: #d2d1c4; --accent: #55631a; --on-accent: #ffffff;
  --over: #9b1c22; --over-bg: #f9e3e1; --act: #7a4a00; --act-bg: #f8e8c6; --prog: #234f7d; --prog-bg: #dfeaf6;
  --done: #17604d; --done-bg: #dcefe8; --hold: #4f4f46; --hold-bg: #e6e5dc;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #171814; --surface: #1f201b; --head: #2a2b24; --hover: #272820; --sel: #2f3718; --cur: #3b4520;
    --text: #ecebe1; --text-2: #b9b8aa; --line: #98978a; --rule: #3a3b32; --accent: #b9c96b; --on-accent: #1a2005;
    --over: #ff9f98; --over-bg: #3d1f1e; --act: #f2bf63; --act-bg: #392a0c; --prog: #9cc4f0; --prog-bg: #1b2b3e;
    --done: #86d6b8; --done-bg: #173128; --hold: #bdbcae; --hold-bg: #33332c;
  }
}
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text);
  font: 0.875rem/1.5 system-ui, "Hiragino Sans", "Yu Gothic", "Noto Sans JP", sans-serif; }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }
[hidden] { display: none !important; }
.page { max-width: 90rem; margin: 0 auto; padding: 0.75rem 1rem 2rem; }
h1 { margin: 0 0 0.5rem; font-size: 1.125rem; }
h1 small { margin-left: 0.5rem; color: var(--text-2); font-weight: 400; font-size: 0.8125rem; }
button { font: inherit; color: inherit; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.bar { display: flex; flex-wrap: wrap; align-items: center; gap: 0.5rem 0.75rem; margin-bottom: 0.25rem; }
.views { display: inline-flex; flex-wrap: wrap; gap: 0.25rem; }
.views button, .reset { padding: 0.375rem 0.75rem; min-height: 2rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; cursor: pointer; }
.views button[aria-pressed="true"] { background: var(--accent); color: var(--on-accent); font-weight: 700; }
.reset { border: 1px solid var(--line); border-radius: 6px; }
.picked { margin: 0; color: var(--text-2); }
.rule { margin: 0 0 0.5rem; color: var(--text-2); font-size: 0.8125rem; }

table { width: 100%; border-collapse: separate; border-spacing: 0; background: var(--surface); }
caption { padding: 0.375rem 0.5rem; text-align: left; font-weight: 700; } caption .total { font-size: 1rem; }
th, td { padding: 0.375rem 0.625rem; text-align: left; vertical-align: top; border-bottom: 1px solid var(--rule); }
thead th { position: sticky; top: 0; z-index: 1; background: var(--head); border-bottom: 1px solid var(--line); font-weight: 600; vertical-align: bottom; }
thead th button { padding: 0.125rem 0; border: 0; text-align: inherit; background: none; cursor: pointer; font-weight: 600; text-decoration: underline; text-underline-offset: 3px; text-decoration-thickness: 1px; }
thead th button:hover { background: var(--hover); }
thead th button .ind { display: inline-block; min-width: 1em; text-decoration: none; }
th[scope="row"] { font-weight: 400; }
.num { text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap; }
.date { white-space: nowrap; font-variant-numeric: tabular-nums; } .c-owner { white-space: nowrap; }
.rel { display: block; color: var(--text-2); font-size: 0.8125rem; } .dash { color: var(--text-2); }

.c-sel { width: 2.25rem; padding-right: 0; }
.c-sel input { width: 1.125rem; height: 1.125rem; margin: 0.1875rem 0 0; accent-color: var(--accent); }
.c-case { width: 36%; } .case { min-width: 0; overflow-wrap: anywhere; }
.case-no { padding: 0; border: 0; white-space: nowrap; background: none; cursor: pointer; font-weight: 700; font-variant-numeric: tabular-nums; color: var(--accent); text-decoration: underline; text-underline-offset: 3px; }
.case-no:hover { background: var(--sel); text-decoration-thickness: 2px; }   /* ホバーは押せる要素だけ。行全体は強調しない */
.cust { margin-left: 0.5rem; }
.owner-sm { display: none; color: var(--text-2); font-size: 0.8125rem; }     /* 狭い幅だけ。担当の列を隠す代わりの 2 行目 */
.title { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; line-clamp: 2; overflow: hidden; color: var(--text-2); font-size: 0.8125rem; }

.st { display: inline-flex; align-items: baseline; gap: 0.25rem; padding: 0 0.5rem; border: 1px solid currentColor; border-radius: 4px; white-space: nowrap; font-weight: 600; font-size: 0.8125rem; line-height: 1.5; }
.st-over { color: var(--over); background: var(--over-bg); } .st-act { color: var(--act); background: var(--act-bg); }
.st-prog { color: var(--prog); background: var(--prog-bg); } .st-done { color: var(--done); background: var(--done-bg); }
.st-hold { color: var(--hold); background: var(--hold-bg); }

tbody tr.is-selected > * { background: var(--sel); } tbody tr.is-current > * { background: var(--cur); }
tbody tr.is-current td.c-sel { box-shadow: inset 4px 0 0 var(--accent); }
.empty { padding: 1rem 0.75rem; background: var(--surface); border-bottom: 1px solid var(--rule); } .empty p { margin: 0 0 0.5rem; }
.detail { margin-top: 1rem; padding: 0.75rem 1rem; background: var(--surface); border: 1px solid var(--line); border-radius: 6px; }
.detail h2 { margin: 0 0 0.5rem; font-size: 1rem; }
.detail dl { display: grid; grid-template-columns: max-content 1fr; gap: 0.25rem 1rem; margin: 0; }
.detail dt { color: var(--text-2); } .detail dd { margin: 0; min-width: 0; overflow-wrap: anywhere; }

/* 狭い幅（60rem 未満）: 列を減らす。案件・対応状況・次の期限だけを残し、担当は案件の列の 2 行目へ */
@media (max-width: 59.99rem) {
  .page { padding: 0.5rem 0.75rem 1.5rem; }
  .c-sel, .c-owner, .c-elapsed, .c-amount, .c-unpaid { display: none; }
  .c-case { width: auto; } th, td { padding: 0.375rem 0.375rem; }
  tbody tr.is-current td.c-sel { box-shadow: none; }
  tbody tr.is-current th.c-case { box-shadow: inset 4px 0 0 var(--accent); }
  .owner-sm, .cust { display: block; margin-left: 0; }
  .case-no { min-height: 2rem; }
  .detail dl { grid-template-columns: 1fr; gap: 0; } .detail dd { margin-bottom: 0.375rem; }
}
/* 狭い幅では、日付・バッジ・案件番号の折り返せない指定を外す。表の幅に収まるうちは、自動の表の幅の計算で割れない。文字を大きくして収まらなくなったときだけ割れる */
@media (max-width: 59.99rem) { .date, .st, .case-no { white-space: normal; overflow-wrap: anywhere; } }
</style>
</head>
<body>
<div class="page">
  <h1>案件一覧<small>こがね案件管理（架空）。今日は 2026/11/16 として表示する</small></h1>
  <div class="bar">
    <div class="views" role="group" aria-label="表示する案件">
      <button type="button" data-view="today" aria-pressed="true">今日対応 <span id="n-today"></span></button>
      <button type="button" data-view="all" aria-pressed="false">すべて <span id="n-all"></span></button>
    </div>
    <button type="button" class="reset" id="reset">並びを初期に戻す</button>
    <p class="picked" id="picked" role="status"></p>
  </div>
  <p class="rule" id="rule"></p>

  <table id="t">
    <caption id="cap"></caption>
    <thead>
      <tr>
        <th scope="col" class="c-sel"><span class="sr">選択</span></th>
        <th scope="col" class="c-case" data-key="no"><button type="button">案件<span class="ind" aria-hidden="true"></span></button></th>
        <th scope="col" class="c-state" data-key="state"><button type="button">対応状況<span class="ind" aria-hidden="true"></span></button></th>
        <th scope="col" class="c-due" data-key="due"><button type="button">次の期限<span class="ind" aria-hidden="true"></span></button></th>
        <th scope="col" class="c-elapsed num" data-key="elapsed"><button type="button">経過（日）<span class="ind" aria-hidden="true"></span></button></th>
        <th scope="col" class="c-owner" data-key="owner"><button type="button">担当<span class="ind" aria-hidden="true"></span></button></th>
        <th scope="col" class="c-amount num" data-key="amount"><button type="button">見積金額（円）<span class="ind" aria-hidden="true"></span></button></th>
        <th scope="col" class="c-unpaid num" data-key="unpaid"><button type="button">未入金（円）<span class="ind" aria-hidden="true"></span></button></th>
      </tr>
    </thead>
    <tbody id="rows"></tbody>
  </table>
  <div class="empty" id="empty" hidden></div>

  <section class="detail" id="detail" aria-labelledby="detail-h">
    <h2 id="detail-h">選んだ案件の要約（詳細画面の代わり）</h2>
    <p id="detail-hint">一覧の案件番号を押すと、ここに一覧へ出していない項目まで出る。</p>
    <dl id="detail-dl" hidden></dl>
  </section>
</div>

<script>
// 架空のデータ。今日は固定にして、描画のたびに期限の見え方が変わらないようにする
const TODAY = '2026-11-16';
const CASES = [
  { no: '2611-018', received: '2026-11-02', contracted: null, customer: '松尾 恵子 様', title: 'キッチンの入れ替え（壁付けから対面へ）', kind: '水まわり', owner: '柳瀬 結衣', stage: '見積', dueKind: '見積の提出', due: '2026-11-13', updated: '2026-11-09 16:20', updatedBy: '柳瀬 結衣', amount: 1284000, paid: null, address: '〇〇市桜台 2 丁目', tel: '000-0000-0001', memo: '搬入経路の階段が狭い。現地で幅を再確認する' },
  { no: '2611-021', received: '2026-11-04', contracted: '2026-11-09', customer: '株式会社 北山ハウジングサービス 賃貸管理部 ご担当者様', title: '外壁塗装と屋上防水の同時工事（全 12 棟のうち第 3 期の 4 棟、足場は 2 期の仮設を再利用）', kind: '外装', owner: '小野寺 隆', stage: '施工', dueKind: '完工の予定', due: '2026-11-16', updated: '2026-11-14 09:05', updatedBy: '小野寺 隆', amount: 12480000, paid: 6240000, address: '〇〇市港町 4 丁目の賃貸 4 棟', tel: '000-0000-0002', memo: '入居者への事前の通知は 11/12 に配布済み' },
  { no: '2610-097', received: '2026-10-12', contracted: '2026-10-29', customer: '田所 勝 様', title: '浴室の改修', kind: '水まわり', owner: '佐伯 和也', stage: '契約', dueKind: '着工の予定', due: '2026-11-11', updated: '2026-11-02 11:40', updatedBy: '佐伯 和也', amount: 1960000, paid: 588000, address: '〇〇市柳町 1 丁目', tel: '000-0000-0003', memo: '施主から着工日の再調整の連絡待ち' },
  { no: '2611-003', received: '2026-11-09', contracted: null, customer: '荒井 美穂 様', title: '玄関ドアの交換', kind: '建具', owner: '三好 彩', stage: '現地調査', dueKind: '現地調査', due: '2026-11-17', updated: '2026-11-13 15:10', updatedBy: '三好 彩', amount: null, paid: null, address: '〇〇市松原 3 丁目', tel: '000-0000-0004', memo: '' },
  { no: '2610-088', received: '2026-10-20', contracted: '2026-10-27', customer: '森下 義雄 様', title: '洗面台の交換', kind: '水まわり', owner: '久保田 誠', stage: '施工', dueKind: '完工の予定', due: '2026-11-25', updated: '2026-11-12 13:30', updatedBy: '久保田 誠', amount: 98000, paid: 98000, address: '〇〇市緑ヶ丘 5 丁目', tel: '000-0000-0005', memo: '' },
  { no: '2610-074', received: '2026-10-06', contracted: '2026-10-21', customer: '石渡 聡 様', title: '屋根の葺き替え', kind: '外装', owner: '佐伯 和也', stage: '施工', dueKind: '完工の予定', due: '2026-12-04', updated: '2026-11-10 17:45', updatedBy: '佐伯 和也', amount: 3780000, paid: 1890000, address: '〇〇市高台 2 丁目', tel: '000-0000-0006', memo: '雨天で 2 日遅れ。残りの日程は天気しだい' },
  { no: '2609-201', received: '2026-09-14', contracted: null, customer: '宮内 さつき 様', title: '和室の洋室化', kind: '内装', owner: '柳瀬 結衣', stage: '保留', dueKind: '', due: null, updated: '2026-10-05 10:00', updatedBy: '柳瀬 結衣', amount: 2350000, paid: null, address: '〇〇市中央 6 丁目', tel: '000-0000-0007', memo: '施主の都合で来春まで保留。連絡は 2 月以降' },
  { no: '2608-134', received: '2026-08-18', contracted: '2026-09-02', customer: '有限会社 青葉ベーカリー 様', title: '店舗厨房の床と排水の改修', kind: '水まわり', owner: '三好 彩', stage: '完了', dueKind: '', due: null, updated: '2026-10-30 18:00', updatedBy: '三好 彩', amount: 5420000, paid: 5420000, address: '〇〇市駅前 1 丁目', tel: '000-0000-0008', memo: '' },
  { no: '2611-009', received: '2026-11-04', contracted: '2026-11-09', customer: '尾上 孝 様', title: '外構フェンスの補修', kind: '外装', owner: '小野寺 隆', stage: '契約', dueKind: '着工の予定', due: '2026-11-16', updated: '2026-11-10 14:20', updatedBy: '小野寺 隆', amount: 412500, paid: 0, address: '〇〇市桜台 4 丁目', tel: '000-0000-0009', memo: '' },
  { no: '2611-025', received: '2026-11-12', contracted: null, customer: '河合 澄子 様', title: '窓の断熱改修（内窓 8 か所）', kind: '建具', owner: '久保田 誠', stage: '見積', dueKind: '見積の提出', due: '2026-11-18', updated: '2026-11-15 10:30', updatedBy: '久保田 誠', amount: 1176000, paid: null, address: '〇〇市港町 2 丁目', tel: '000-0000-0010', memo: '' },
  { no: '2610-061', received: '2026-10-27', contracted: '2026-11-04', customer: '中條 保 様', title: 'トイレの交換', kind: '水まわり', owner: '柳瀬 結衣', stage: '施工', dueKind: '完工の予定', due: '2026-11-14', updated: '2026-11-13 12:00', updatedBy: '柳瀬 結衣', amount: 286000, paid: 100000, address: '〇〇市柳町 7 丁目', tel: '000-0000-0011', memo: '' },
  { no: '2611-030', received: '2026-11-16', contracted: null, customer: '野沢 公平 様', title: '壁紙の張り替え', kind: '内装', owner: null, stage: '受付', dueKind: '現地調査', due: '2026-11-16', updated: '2026-11-16 08:10', updatedBy: '受付', amount: null, paid: null, address: '〇〇市松原 1 丁目', tel: '000-0000-0012', memo: '担当が未割当' }
];
// 確認用: location.hash に #rows=0 や #rows=1 を付けると、件数を変えて描画できる
const m = /rows=(\d+)/.exec(location.hash);
const DATA = m ? CASES.slice(0, Number(m[1])) : CASES;

const dayNum = (s) => { const [y, mo, d] = s.slice(0, 10).split('-').map(Number); return Math.round(Date.UTC(y, mo - 1, d) / 86400000); };
const TODAYN = dayNum(TODAY);
const STATES = { over: ['期限超過', '▲', 0], act: ['要対応', '◆', 1], prog: ['進行中', '●', 2], hold: ['保留', '‖', 3], done: ['完了', '✓', 4] };   // [文字, 印, 並びの順]
// 対応状況は 1 案件に 1 つ（工程と期限から導く）。日数はラベルに埋めず、次の期限の列に出す
function derive(r) {
  const diff = r.due ? dayNum(r.due) - TODAYN : null;
  let state = 'prog';
  if (r.stage === '完了') state = 'done';
  else if (r.stage === '保留') state = 'hold';
  else if (diff !== null && diff < 0) state = 'over';
  else if (diff !== null && diff <= 2) state = 'act';
  return { ...r, diff, state, elapsed: TODAYN - dayNum(r.updated),
    unpaid: r.paid === null || r.amount === null ? null : r.amount - r.paid };
}
const ROWS = DATA.map(derive);
const isToday = (r) => r.state === 'over' || r.diff === 0;   // 今日対応 = 期限超過、または次の期限が今日

const KEYS = {
  no: (r) => r.no, state: (r) => STATES[r.state][2], due: (r) => r.due ? dayNum(r.due) : null,
  elapsed: (r) => r.elapsed, owner: (r) => r.owner, amount: (r) => r.amount, unpaid: (r) => r.unpaid
};
const DEFAULT_SORT = { key: 'due', dir: 'asc' };
let sort = { ...DEFAULT_SORT }, view = 'today';
const selected = new Set();
let current = null;

function compare(a, b) {
  const va = KEYS[sort.key](a), vb = KEYS[sort.key](b);
  if (va === null && vb !== null) return 1;          // 空値は並べ替えの向きに関わらず末尾
  if (vb === null && va !== null) return -1;
  if (va !== null && va !== vb) {
    const c = va < vb ? -1 : 1;
    return sort.dir === 'asc' ? c : -c;
  }
  return b.elapsed - a.elapsed || (a.no < b.no ? -1 : 1);   // 同じなら経過が長い順
}

const el = (tag, cls, text) => { const e = document.createElement(tag); if (cls) e.className = cls; if (text !== undefined) e.textContent = text; return e; };
const yen = (n) => n.toLocaleString('ja-JP');
const ymd = (s) => s.slice(0, 10).replaceAll('-', '/');
function blank(td) { td.append(el('span', 'sr', '未設定')); return td; }                     // 未設定は空欄
function none(td) { td.append(el('span', 'dash', '-'), el('span', 'sr', 'なし')); return td; }   // 存在しない項目は「-」

function row(r) {
  const tr = el('tr');
  tr.dataset.no = r.no;
  const sel = el('td', 'c-sel');
  const cb = el('input'); cb.type = 'checkbox'; cb.checked = selected.has(r.no);
  cb.setAttribute('aria-label', r.no + ' を選択');
  cb.addEventListener('change', () => { cb.checked ? selected.add(r.no) : selected.delete(r.no); tr.classList.toggle('is-selected', cb.checked); showPicked(); });
  sel.append(cb);

  const th = el('th', 'c-case'); th.scope = 'row';
  const box = el('div', 'case');
  const open = el('button', 'case-no', r.no); open.type = 'button';
  open.addEventListener('click', () => { current = r.no; markCurrent(); showDetail(r); });
  const own = el('div', 'owner-sm', '担当 ' + (r.owner || '未設定'));   // 狭い幅だけ見える。広い幅は担当の列
  box.append(open, own, el('span', 'cust', r.customer), el('div', 'title', r.title));
  th.append(box);

  const st = el('td', 'c-state'); const s = STATES[r.state];
  const badge = el('span', 'st st-' + r.state); badge.append(el('span', null, s[1]), el('span', null, s[0]));
  badge.firstChild.setAttribute('aria-hidden', 'true');
  st.append(badge);

  const due = el('td', 'c-due date');
  if (r.due) {
    const t = el('time', null, ymd(r.due)); t.dateTime = r.due; due.append(t);
    due.append(el('span', 'rel', r.diff < 0 ? (-r.diff) + ' 日超過' : r.diff === 0 ? '今日' : 'あと ' + r.diff + ' 日'));
  } else none(due);

  const el1 = el('td', 'c-elapsed num', String(r.elapsed));
  const owner = el('td', 'c-owner'); r.owner ? owner.append(r.owner) : blank(owner);
  const amount = el('td', 'c-amount num'); r.amount === null ? blank(amount) : amount.append(yen(r.amount));
  const unpaid = el('td', 'c-unpaid num'); r.unpaid === null ? none(unpaid) : unpaid.append(yen(r.unpaid));
  tr.append(sel, th, st, due, el1, owner, amount, unpaid);
  tr.classList.toggle('is-selected', selected.has(r.no));
  tr.classList.toggle('is-current', current === r.no);
  if (current === r.no) open.setAttribute('aria-current', 'true');
  return tr;
}

function markCurrent() {
  document.querySelectorAll('#rows tr').forEach((tr) => {
    const on = tr.dataset.no === current;
    tr.classList.toggle('is-current', on);
    const b = tr.querySelector('.case-no');
    on ? b.setAttribute('aria-current', 'true') : b.removeAttribute('aria-current');
  });
}
function showPicked() { document.getElementById('picked').textContent = selected.size ? selected.size + ' 件を選択中' : ''; }

function showDetail(r) {
  const dl = document.getElementById('detail-dl');
  dl.replaceChildren();
  const add = (k, v) => { dl.append(el('dt', null, k), el('dd', null, v)); };
  add('案件番号', r.no); add('顧客', r.customer); add('工事名', r.title); add('工種', r.kind);
  add('住所', r.address); add('電話番号', r.tel); add('担当', r.owner || '未割当');
  add('工程', r.stage + (r.dueKind ? '（次の期限は ' + r.dueKind + '）' : ''));
  add('受付日', ymd(r.received)); add('契約日', r.contracted ? ymd(r.contracted) : '-');
  add('次の期限', r.due ? ymd(r.due) : '-');
  add('最終更新', r.updated.replaceAll('-', '/') + '（' + r.elapsed + ' 日前、' + r.updatedBy + '）');
  add('見積金額（円）', r.amount === null ? '未設定' : yen(r.amount));
  add('入金済み（円）', r.paid === null ? '-' : yen(r.paid));
  add('未入金（円）', r.unpaid === null ? '-' : yen(r.unpaid));
  add('メモ', r.memo || '（なし）');
  dl.hidden = false; document.getElementById('detail-hint').hidden = true;
}
function clearDetail() { document.getElementById('detail-dl').hidden = true; document.getElementById('detail-hint').hidden = false; }

const SORT_NAME = { no: '案件番号', state: '対応状況', due: '次の期限', elapsed: '経過', owner: '担当', amount: '見積金額', unpaid: '未入金' };
function render() {
  const list = ROWS.filter((r) => view === 'all' || isToday(r)).sort(compare);
  const body = document.getElementById('rows');
  body.replaceChildren(...list.map(row));
  document.getElementById('n-today').textContent = ROWS.filter(isToday).length + ' 件';
  document.getElementById('n-all').textContent = ROWS.length + ' 件';
  const cap = document.getElementById('cap');
  cap.replaceChildren(el('span', 'total', list.length + ' 件'), document.createTextNode('（' + (view === 'today' ? '今日対応' : 'すべて') + '。全 ' + ROWS.length + ' 件）'));
  const isDefault = sort.key === DEFAULT_SORT.key && sort.dir === DEFAULT_SORT.dir;
  document.getElementById('rule').textContent = isDefault
    ? '並び: 次の期限が早い順。同じ日は経過が長い順。期限が無い案件は末尾。今日対応は、期限超過か、次の期限が今日の案件。'
    : '並び: ' + SORT_NAME[sort.key] + 'の' + (sort.dir === 'asc' ? '昇順' : '降順') + '。同じ値は経過が長い順。空は末尾。';
  document.querySelectorAll('thead th[data-key]').forEach((th) => {
    const on = th.dataset.key === sort.key;
    on ? th.setAttribute('aria-sort', sort.dir === 'asc' ? 'ascending' : 'descending') : th.removeAttribute('aria-sort');
    th.querySelector('.ind').textContent = on ? (sort.dir === 'asc' ? '↑' : '↓') : '';
  });
  const empty = document.getElementById('empty');
  empty.hidden = list.length > 0;
  document.getElementById('t').hidden = list.length === 0 && ROWS.length === 0;
  empty.replaceChildren();
  if (!list.length) {
    if (ROWS.length === 0) empty.append(el('p', null, '案件はまだ登録されていない。'));   // データ無し
    else {                                                                               // 絞り込みで 0 件
      empty.append(el('p', null, '今日対応の案件は 0 件。期限超過と、期限が今日の案件は見つからなかった。'));
      const b = el('button', 'reset', 'すべての案件を見る'); b.type = 'button'; b.addEventListener('click', () => { setView('all'); document.querySelector('.views [data-view=all]').focus(); });
      empty.append(b);
    }
  }
  if (current && !list.some((r) => r.no === current)) { current = null; clearDetail(); }
}
function setView(v) {
  view = v; selected.clear(); showPicked();
  document.querySelectorAll('.views button').forEach((b) => b.setAttribute('aria-pressed', String(b.dataset.view === v)));
  render();
}
document.querySelectorAll('.views button').forEach((b) => b.addEventListener('click', () => setView(b.dataset.view)));
document.querySelectorAll('thead th[data-key] button').forEach((b) => b.addEventListener('click', () => {
  const key = b.parentElement.dataset.key;
  sort = sort.key === key ? { key, dir: sort.dir === 'asc' ? 'desc' : 'asc' } : { key, dir: 'asc' };
  render();
}));
document.getElementById('reset').addEventListener('click', () => { sort = { ...DEFAULT_SORT }; render(); });
render();
</script>
</body>
</html>
```

- 表は `table`・`caption`・`th scope` で組み、並べ替えは見出しの中のボタンで操作し、`aria-sort` を付ける。並べ替えで表を作り直しても、フォーカスは見出しのボタンに残る
- 新しい機能と、非対応のときの姿（対応状況は本 skill で照合していない）: `line-clamp`（工事名の 2 行切り。非対応なら全文が出る）、`accent-color`（チェックの色。非対応なら既定の色）、`clip-path`（読み上げ専用の文字を隠す）、JavaScript の `replaceAll`・`replaceChildren`（古いブラウザーでは動かない）。新しい色の指定（`oklch()` など）は使わない
- `hidden` 属性で出し入れする要素は、CSS の `display` の指定に負けないよう、全体の規則 `[hidden] { display: none !important; }` で隠す（`display: grid` や `display: flex` を持つ要素は、この規則が無いと `hidden` を付けても隠れない）
- `CASES` は、次の期限（`due`）と、その種類（`dueKind`）を、工程から導いた値で持つ。DB の日付 6 列のうち、一覧に出す次の期限の元になる 4 列は省き、要約パネルに出す受付日（`received`）と契約日（`contracted`。契約前は `null`）だけを持つ。導出の規則は共有設定のとおり
- 動きは使わない（`prefers-reduced-motion` の分岐は要らない）
- UI ライブラリの表の部品を使う場合は、先に `../references/library-defaults.md` の「既定値の台帳」の 1（数字）・3（状態）・7（狭い画面）・10（並べ替え・支援技術）を確かめる。見た目やコードは写さず、列・状態・見出しの定義（`list-from-db-columns.md` の「列の対応表」）を先に作る
