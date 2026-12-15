# 例: 表の中の視覚化（案件の一覧と月次の受注） — コード断片

`in-table-visual-cues.md` から分けた「コード断片」の節。依頼・構成などの本体は [in-table-visual-cues.md](in-table-visual-cues.md) を見る。

## コード断片

1 ファイルの HTML。ブラウザーで開くとそのまま動く。外部のライブラリ・フォント・画像・計測は使わない。データの描画は `textContent` と要素の組み立てで行い、生のデータを `innerHTML` に入れない。ダークは `prefers-color-scheme` で切り替える。URL の末尾に `#rows=1` や `#rows=0` を付けると、件数を変えて見られる（棒の尺度は全件の最大のまま）。「今日」は 2026-11-16 に固定してある。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>こがね案件管理 表の中の視覚化</title>
<style>
:root {
  color-scheme: light dark;
  --bg: #f1f0ea; --surface: #fbfaf6; --head: #e7e6dc;
  --text: #25251e; --text-2: #52524a; --line: #76755f; --rule: #d2d1c4;
  --accent: #55631a;
  --over: #9b1c22; --over-bg: #f9e3e1; --act: #7a4a00; --act-bg: #f8e8c6;
  --prog: #234f7d; --prog-bg: #dfeaf6; --done: #17604d; --done-bg: #dcefe8;
  --hold: #4f4f46; --hold-bg: #e6e5dc;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #171814; --surface: #1f201b; --head: #2a2b24;
    --text: #ecebe1; --text-2: #b9b8aa; --line: #98978a; --rule: #3a3b32;
    --accent: #b9c96b;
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
.page { max-width: 90rem; margin: 0 auto; padding: 0.75rem 1rem 2rem; }
h1 { margin: 0 0 0.5rem; font-size: 1.125rem; }
.note { margin: 0.375rem 0 0; color: var(--text-2); font-size: 0.8125rem; }
.tw { position: relative; margin-top: 1.25rem; overflow-x: auto; }   /* 200% など表が収まらないときだけ、表の中で横に動く。焦点が入るのでキーボードで動かせる */
table { width: 100%; border-collapse: separate; border-spacing: 0; background: var(--surface); }
caption { padding: 0.375rem 0.5rem; text-align: left; font-weight: 700; }
th, td { padding: 0.375rem 0.625rem; text-align: left; vertical-align: top; border-bottom: 1px solid var(--rule); }
thead th { background: var(--head); border-bottom: 1px solid var(--line); font-weight: 600; vertical-align: bottom; }
th[scope="row"] { font-weight: 400; }
.num { text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap; }
.rel { display: block; color: var(--text-2); font-size: 0.8125rem; font-variant-numeric: tabular-nums; }
.dash { color: var(--text-2); }
.date { white-space: nowrap; font-variant-numeric: tabular-nums; }
.no { font-weight: 700; font-variant-numeric: tabular-nums; color: var(--accent); }
.cust { margin-left: 0.5rem; overflow-wrap: anywhere; }
.title { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; line-clamp: 2; overflow: hidden; color: var(--text-2); font-size: 0.8125rem; }
.c-case { width: 34%; }

.st { display: inline-flex; gap: 0.25rem; padding: 0 0.5rem; border: 1px solid currentColor; border-radius: 4px; white-space: nowrap; font-weight: 600; font-size: 0.8125rem; }
.st-over { color: var(--over); background: var(--over-bg); } .st-act { color: var(--act); background: var(--act-bg); }
.st-prog { color: var(--prog); background: var(--prog-bg); } .st-done { color: var(--done); background: var(--done-bg); }
.st-hold { color: var(--hold); background: var(--hold-bg); }

/* データバー: 未入金の列だけ。尺度は全件の最大で固定し、棒は 0 から。数値は棒の外に併記する。
   棒の列と数値の列を固定幅にして、棒の起点を全行でそろえる（数値の桁で起点がずれない） */
.unpaid { display: inline-grid; grid-template-columns: 5rem 6rem; align-items: center; column-gap: 0.5rem; }
.unpaid > span:last-child { text-align: right; }
.track { display: block; width: 5rem; height: 0.5rem; }
.track i { display: block; height: 100%; width: calc(var(--p) * 1%); min-width: 2px; background: var(--line); }
.nw { white-space: nowrap; }

/* 前月比: 符号と矢印と文字。色は付けない */
.diff { white-space: nowrap; font-variant-numeric: tabular-nums; }
.diff .main { font-weight: 600; }
.diff .sub { display: block; white-space: normal; color: var(--text-2); font-size: 0.8125rem; }
table.month thead th { white-space: normal; }

@media (max-width: 59.99rem) {
  .c-upd, .c-amount, .c-unpaid, .wide-only { display: none; }
  .c-case { width: auto; }
  th, td { padding: 0.375rem 0.375rem; }
  .cust { display: block; margin-left: 0; }
}
@media (max-width: 30rem) { .diff .sub.amt { display: none; } .page { padding-left: 0.5rem; padding-right: 0.5rem; } table.month th, table.month td { padding-left: 0.1875rem; padding-right: 0.1875rem; } }
@media (max-width: 19rem) { .date, .st { white-space: normal; overflow-wrap: anywhere; } }
</style>
</head>
<body>
<div class="page">
  <h1>表の中の視覚化<small class="rel">こがね案件管理（架空）。今日は 2026/11/16、時刻は日本時間</small></h1>
  <div class="tw" role="region" aria-labelledby="cap" tabindex="0">
  <table id="t">
    <caption id="cap"></caption>
    <thead>
      <tr>
        <th scope="col" class="c-case">案件</th>
        <th scope="col">対応状況</th>
        <th scope="col">次の期限</th>
        <th scope="col" class="c-upd">最終更新<span class="nw">（日本時間）</span></th>
        <th scope="col" class="c-amount num">見積金額（円）</th>
        <th scope="col" class="c-unpaid num">未入金（円）</th>
      </tr>
    </thead>
    <tbody id="rows"></tbody>
  </table>
  </div>
  <p class="note" id="empty" hidden>案件はまだ登録されていない。</p>
  <p class="note wide-only">未入金の棒は、0 から全件の最大（<span id="max"></span> 円）までの長さ。絞り込んでも尺度は変わらない。数値を必ず併記する。</p>

  <div class="tw" role="region" aria-labelledby="mcap" tabindex="0">
  <table id="m" class="month">
    <caption id="mcap">月次の受注（2026/06 から 2026/11）</caption>
    <thead>
      <tr>
        <th scope="col">月</th>
        <th scope="col" class="num">受注（件）</th>
        <th scope="col" class="num">受注金額（円）</th>
        <th scope="col" class="num">前月比<span class="nw">（金額）</span></th>
      </tr>
    </thead>
    <tbody id="mrows"></tbody>
  </table>
  </div>
  <p class="note">前月比は、暦月の通月どうしの受注金額で、（当月 − 前月）÷ 前月。2026/11 は 15 日までの途中なので、通月の 10 月とは比べない。</p>
  <p class="note" id="yoy"></p>
</div>

<script>
// 架空のデータ。今日は固定にして、描画のたびに期限の見え方が変わらないようにする
const TODAY = '2026-11-16';
const CASES = [
  { no: '2611-018', customer: '松尾 恵子 様', title: 'キッチンの入れ替え（壁付けから対面へ）', stage: '見積', due: '2026-11-13', updated: '2026-11-09 16:20', amount: 1284000, paid: null },
  { no: '2611-021', customer: '株式会社 北山ハウジングサービス 賃貸管理部 ご担当者様', title: '外壁塗装と屋上防水の同時工事（全 12 棟のうち第 3 期の 4 棟、足場は 2 期の仮設を再利用）', stage: '施工', due: '2026-11-16', updated: '2026-11-14 09:05', amount: 12480000, paid: 6240000 },
  { no: '2610-097', customer: '田所 勝 様', title: '浴室の改修', stage: '契約', due: '2026-11-11', updated: '2026-11-02 11:40', amount: 1960000, paid: 588000 },
  { no: '2611-003', customer: '荒井 美穂 様', title: '玄関ドアの交換', stage: '現地調査', due: '2026-11-17', updated: '2026-11-13 15:10', amount: null, paid: null },
  { no: '2610-088', customer: '森下 義雄 様', title: '洗面台の交換', stage: '施工', due: '2026-11-25', updated: '2026-11-12 13:30', amount: 98000, paid: 98000 },
  { no: '2610-074', customer: '石渡 聡 様', title: '屋根の葺き替え', stage: '施工', due: '2026-12-04', updated: '2026-11-10 17:45', amount: 3780000, paid: 1890000 },
  { no: '2609-201', customer: '宮内 さつき 様', title: '和室の洋室化', stage: '保留', due: null, updated: '2026-10-05 10:00', amount: 2350000, paid: null },
  { no: '2608-134', customer: '有限会社 青葉ベーカリー 様', title: '店舗厨房の床と排水の改修', stage: '完了', due: null, updated: '2026-10-30 18:00', amount: 5420000, paid: 5420000 },
  { no: '2611-009', customer: '尾上 孝 様', title: '外構フェンスの補修', stage: '契約', due: '2026-11-16', updated: '2026-11-10 14:20', amount: 412500, paid: 0 },
  { no: '2611-025', customer: '河合 澄子 様', title: '窓の断熱改修（内窓 8 か所）', stage: '見積', due: '2026-11-18', updated: '2026-11-15 10:30', amount: 1176000, paid: null },
  { no: '2610-061', customer: '中條 保 様', title: 'トイレの交換', stage: '施工', due: '2026-11-14', updated: '2026-11-13 12:00', amount: 286000, paid: 100000 },
  { no: '2611-030', customer: '野沢 公平 様', title: '壁紙の張り替え', stage: '受付', due: '2026-11-16', updated: '2026-11-16 08:10', amount: null, paid: null }
];
// 月次の受注（架空）。2026/11 は 15 日までの途中の値
const MONTHS = [
  { m: '2026-06', n: 18, yen: 31200000 }, { m: '2026-07', n: 21, yen: 36750000 }, { m: '2026-08', n: 15, yen: 24300000 },
  { m: '2026-09', n: 19, yen: 33900000 }, { m: '2026-10', n: 23, yen: 41400000 }, { m: '2026-11', n: 11, yen: 17600000, partial: '15 日まで' }
];
const LAST_YEAR = { m: '2025-10', n: 20, yen: 35800000 };

const dn = (s) => { const [y, m, d] = s.slice(0, 10).split('-').map(Number); return Math.round(Date.UTC(y, m - 1, d) / 86400000); };
const TODAYN = dn(TODAY);
const ymd = (s) => s.slice(0, 10).replaceAll('-', '/');
const yen = (n) => n.toLocaleString('ja-JP');
const el = (tag, cls, text) => { const e = document.createElement(tag); if (cls) e.className = cls; if (text !== undefined) e.textContent = text; return e; };
const $ = (id) => document.getElementById(id);
const blank = (td) => { td.append(el('span', 'sr', '未設定')); return td; };
const none = (td) => { td.append(el('span', 'dash', '-'), el('span', 'sr', 'なし')); return td; };

function derive(r) {
  const diff = r.due ? dn(r.due) - TODAYN : null;
  let state = ['prog', '●', '進行中'];
  if (r.stage === '完了') state = ['done', '✓', '完了'];
  else if (r.stage === '保留') state = ['hold', '‖', '保留'];
  else if (diff !== null && diff < 0) state = ['over', '▲', '期限超過'];
  else if (diff !== null && diff <= 2) state = ['act', '◆', '要対応'];
  return { ...r, diff, state, elapsed: TODAYN - dn(r.updated), unpaid: r.paid === null || r.amount === null ? null : r.amount - r.paid };
}
const ALL = CASES.map(derive);
const MAX_UNPAID = Math.max(...ALL.map((r) => r.unpaid ?? 0));   // 尺度は全件の最大。表示件数で変えない
const m = /rows=(\d+)/.exec(location.hash);
const ROWS = (m ? ALL.slice(0, Number(m[1])) : ALL).sort((a, b) => (a.due === null) - (b.due === null) || (a.due < b.due ? -1 : a.due > b.due ? 1 : 0) || b.elapsed - a.elapsed);

function row(r) {
  const tr = el('tr');
  const th = el('th', 'c-case'); th.scope = 'row';
  const box = el('div'); box.append(el('span', 'no', r.no), el('span', 'cust', r.customer), Object.assign(el('div', 'title', r.title), { title: r.title })); th.append(box);

  const st = el('td'); const badge = el('span', 'st st-' + r.state[0]); const mark = el('span', null, r.state[1]); mark.setAttribute('aria-hidden', 'true');
  badge.append(mark, el('span', null, r.state[2])); st.append(badge);

  const due = el('td', 'date');
  if (r.due) {
    const t = el('time', null, ymd(r.due)); t.dateTime = r.due; due.append(t);
    due.append(el('span', 'rel', r.diff < 0 ? (-r.diff) + ' 日超過' : r.diff === 0 ? '今日' : 'あと ' + r.diff + ' 日'));
  } else none(due);

  // 相対（主）と絶対（従）を併記する。絶対はホバーに隠さず、画面に出す
  const upd = el('td', 'c-upd date');
  const t2 = el('time'); t2.dateTime = r.updated.replace(' ', 'T') + ':00+09:00';
  t2.append(el('span', null, r.elapsed === 0 ? '今日' : r.elapsed + ' 日前'), document.createTextNode(' '), el('span', 'rel', r.updated.replaceAll('-', '/')));
  upd.append(t2);

  const amount = el('td', 'c-amount num'); r.amount === null ? blank(amount) : amount.append(yen(r.amount));

  const unpaid = el('td', 'c-unpaid num');
  if (r.unpaid === null) none(unpaid);                    // 契約前など、未入金が存在しない
  else {
    const box2 = el('div', 'unpaid'), tr2 = el('span', 'track'); tr2.setAttribute('aria-hidden', 'true');   // 棒の列は全行に置く
    if (r.unpaid > 0) {                                    // 0 円は棒を描かない（数値の「0」だけ）
      const bar = el('i'); bar.style.setProperty('--p', (r.unpaid / MAX_UNPAID * 100).toFixed(1)); tr2.append(bar);
    }
    box2.append(tr2, el('span', null, yen(r.unpaid))); unpaid.append(box2);
  }
  tr.append(th, st, due, upd, amount, unpaid);
  return tr;
}

function diffCell(cur, prev) {
  const td = el('td', 'num diff');
  if (!prev) { none(td); return td; }
  const d = cur.yen - prev.yen, pct = d / prev.yen * 100;
  const sign = d > 0 ? '+' : d < 0 ? '−' : '±';
  const arrow = d > 0 ? '↑' : d < 0 ? '↓' : '→';
  const main = el('span', 'main'); main.setAttribute('aria-hidden', 'true');
  main.append(arrow + ' ' + sign + Math.abs(pct).toFixed(1) + '%');
  const sub = el('span', 'sub amt'); sub.setAttribute('aria-hidden', 'true');
  sub.append(sign + yen(Math.abs(d)));
  td.append(main, sub, el('span', 'sr', '前月より ' + Math.abs(pct).toFixed(1) + '% ' + (d > 0 ? '増' : d < 0 ? '減' : '変化なし') + '。差は ' + yen(Math.abs(d)) + ' 円'));
  return td;
}
function renderMonths() {
  const body = $('mrows'); body.replaceChildren();
  MONTHS.forEach((x, i) => {
    const tr = el('tr'); const th = el('th'); th.scope = 'row';
    th.append(x.m.replace('-', '/')); if (x.partial) th.append(el('span', 'nw', '（' + x.partial + '）'));   // 括弧の部分は割らない
    const tdn = el('td', 'num', String(x.n)), tdy = el('td', 'num', yen(x.yen));
    let diff;
    if (x.partial) { diff = el('td', 'num diff'); none(diff); diff.append(el('span', 'sub', '途中のため比べない')); }   // 通月と比べない
    else diff = diffCell(x, MONTHS[i - 1]);
    tr.append(th, tdn, tdy, diff); body.append(tr);
  });
  const c = MONTHS.find((x) => x.m === '2026-10'), p = (c.yen - LAST_YEAR.yen) / LAST_YEAR.yen * 100, q = (c.n - LAST_YEAR.n) / LAST_YEAR.n * 100;
  $('yoy').textContent = '2026/10 の前年同月（2025/10）比: 受注金額 ↑ +' + p.toFixed(1) + '%（' + yen(LAST_YEAR.yen) + ' から ' + yen(c.yen) + ' 円）、受注 ↑ +' + q.toFixed(1) + '%（' + LAST_YEAR.n + ' から ' + c.n + ' 件）。';
}
$('cap').textContent = '案件（' + ROWS.length + ' 件。次の期限が早い順、同じ日は最終更新が古い順）';
$('rows').replaceChildren(...ROWS.map(row));
$('max').textContent = yen(MAX_UNPAID);
$('empty').hidden = ROWS.length > 0;
renderMonths();
</script>
</body>
</html>
```

- 表は `table`・`caption`・`th scope` で組む。並べ替えは、この例では省いた（`list-from-db-columns.md` の見出しのボタンと `aria-sort`）。既定の並びは、次の期限が早い順、同じ日は最終更新が古い順
- 棒の幅は、`bar.style.setProperty('--p', …)` で CSS のカスタムプロパティに渡し、`calc(var(--p) * 1%)` で長さにする。データを属性やスタイルの文字列に連結しない
- 新しい機能と、非対応のときの姿（対応状況は本 skill で照合していない）: `line-clamp`（工事名の 2 行切り。非対応なら全文）、`clip-path`（読み上げ専用の文字を隠す）、`calc()` と CSS カスタムプロパティの組み合わせ（棒の幅。非対応のときの姿は測っていない。未検証）、JavaScript の `replaceAll`・`replaceChildren`・`??`。新しい色の指定（`oklch()` など）は使わない。動きは使わない（`prefers-reduced-motion` の分岐は要らない）
- `hidden` 属性で出し入れする要素は、CSS の `display` の指定に負けないよう、全体の規則 `[hidden] { display: none !important; }` で隠す（`display: grid` や `display: flex` を持つ要素は、この規則が無いと `hidden` を付けても隠れない）
- UI ライブラリの表の部品を使う場合は、先に `../references/library-defaults.md` の「既定値の台帳」の 1（数字）・3（状態）・11（日付・時刻）を確かめる。見た目やコードは写さず、どの列に図を置くかの判断（`in-table-visual-cues.md` の「データバーを置く列・置かない列」の表）を先に決める
