# 例: 絞り込み・保存したビュー・一括操作（案件一覧） — コード断片（続き）

`filters-views-bulk-actions.md` から分けた「コード断片」の続き。[filters-views-bulk-actions-code.md](filters-views-bulk-actions-code.md) の続き（`<script>` から `</html>` まで）。

## コード断片（続き）

```html
<script>
// 架空のデータ。今日と利用者は固定。件数は確認用の値（#page=3 でページ件数、#rows=0 で案件なし）
const TODAY = '2026-11-16', ME = '小野寺 隆';   // ME は工程管理の担当で、管理者ではない
const PAGE = Math.max(1, Number((/page=(\d+)/.exec(location.hash) || [0, 5])[1]));   // 0 以下は 1 にする
const dayNum = (s) => { const [y, m, d] = s.slice(0, 10).split('-').map(Number); return Math.round(Date.UTC(y, m - 1, d) / 864e5); };
const T = dayNum(TODAY), addDays = (s, n) => new Date((dayNum(s) + n) * 864e5).toISOString().slice(0, 10);
let CASES = [
  { no: '2611-018', customer: '松尾 恵子 様', title: 'キッチンの入れ替え（壁付けから対面へ）', kind: '水まわり', owner: '柳瀬 結衣', stage: '見積', due: '2026-11-13', updated: '2026-11-09', amount: 1284000, paid: null },
  { no: '2611-021', customer: '株式会社 北山ハウジングサービス 賃貸管理部 ご担当者様', title: '外壁塗装と屋上防水の同時工事（全 12 棟のうち第 3 期の 4 棟、足場は 2 期の仮設を再利用）', kind: '外装', owner: '小野寺 隆', stage: '施工', due: '2026-11-16', updated: '2026-11-14', amount: 12480000, paid: 6240000 },
  { no: '2610-097', customer: '田所 勝 様', title: '浴室の改修', kind: '水まわり', owner: '佐伯 和也', stage: '契約', due: '2026-11-11', updated: '2026-11-02', amount: 1960000, paid: 588000 },
  { no: '2611-003', customer: '荒井 美穂 様', title: '玄関ドアの交換', kind: '建具', owner: '三好 彩', stage: '現地調査', due: '2026-11-17', updated: '2026-11-13', amount: null, paid: null },
  { no: '2610-088', customer: '森下 義雄 様', title: '洗面台の交換', kind: '水まわり', owner: '久保田 誠', stage: '施工', due: '2026-11-25', updated: '2026-11-12', amount: 98000, paid: 98000 },
  { no: '2610-074', customer: '石渡 聡 様', title: '屋根の葺き替え', kind: '外装', owner: '佐伯 和也', stage: '施工', due: '2026-12-04', updated: '2026-11-10', amount: 3780000, paid: 1890000 },
  { no: '2609-201', customer: '宮内 さつき 様', title: '和室の洋室化', kind: '内装', owner: '柳瀬 結衣', stage: '保留', due: null, updated: '2026-10-05', amount: 2350000, paid: null },
  { no: '2608-134', customer: '有限会社 青葉ベーカリー 様', title: '店舗厨房の床と排水の改修', kind: '水まわり', owner: '三好 彩', stage: '完了', due: null, updated: '2026-10-30', amount: 5420000, paid: 5420000 },
  { no: '2611-009', customer: '尾上 孝 様', title: '外構フェンスの補修', kind: '外装', owner: '小野寺 隆', stage: '契約', due: '2026-11-16', updated: '2026-11-10', amount: 412500, paid: 0 },
  { no: '2611-025', customer: '河合 澄子 様', title: '窓の断熱改修（内窓 8 か所）', kind: '建具', owner: '久保田 誠', stage: '見積', due: '2026-11-18', updated: '2026-11-15', amount: 1176000, paid: null },
  { no: '2610-061', customer: '中條 保 様', title: 'トイレの交換', kind: '水まわり', owner: '柳瀬 結衣', stage: '施工', due: '2026-11-14', updated: '2026-11-13', amount: 286000, paid: 100000 },
  { no: '2611-030', customer: '野沢 公平 様', title: '壁紙の張り替え', kind: '内装', owner: null, stage: '受付', due: '2026-11-16', updated: '2026-11-16', amount: null, paid: null }
];
const mr = /rows=(\d+)/.exec(location.hash); if (mr) CASES = CASES.slice(0, Number(mr[1]));
const STAFF = ['柳瀬 結衣', '小野寺 隆', '佐伯 和也', '三好 彩', '久保田 誠'], KINDS = ['水まわり', '外装', '内装', '建具'];
const ST = { over: ['▲', '期限超過'], act: ['◆', '要対応'], prog: ['●', '進行中'], hold: ['‖', '保留'], done: ['✓', '完了'] };
function d(r) {
  const diff = r.due ? dayNum(r.due) - T : null; let st = 'prog';
  if (r.stage === '完了') st = 'done'; else if (r.stage === '保留') st = 'hold';
  else if (diff !== null && diff < 0) st = 'over'; else if (diff !== null && diff <= 2) st = 'act';
  return { ...r, diff, st, elapsed: T - dayNum(r.updated), unpaid: r.amount === null || r.paid === null ? null : r.amount - r.paid };
}
const isToday = (r) => r.st === 'over' || r.diff === 0;
const BLANK = { owner: '', kind: '', st: '', unpaid: false, today: false, ids: null };
const SHARED = [{ id: 'today', name: '今日対応', f: { today: true }, def: true }, { id: 'over', name: '期限超過', f: { st: 'over' } },
  { id: 'unpaid', name: '未入金あり', f: { unpaid: true } }, { id: 'none', name: '担当未割当', f: { owner: '-' } }];
const MINE = [{ id: 'mine', name: '自分の担当', f: { owner: ME } }];
const full = (f) => ({ ...BLANK, ...f });
const same = (a, b) => ['owner', 'kind', 'st', 'unpaid', 'today'].every((k) => a[k] === b[k]) && !a.ids && !b.ids;
const match = (r, f) => (!f.owner || (f.owner === '-' ? !r.owner : r.owner === f.owner)) && (!f.kind || r.kind === f.kind) && (!f.st || r.st === f.st)
  && (!f.unpaid || r.unpaid > 0) && (!f.today || isToday(r)) && (!f.ids || f.ids.includes(r.no));
const cmp = (a, b) => (a.due === b.due ? 0 : a.due === null ? 1 : b.due === null ? -1 : a.due < b.due ? -1 : 1) || b.elapsed - a.elapsed || (a.no < b.no ? -1 : 1);
let F = full(SHARED[0].f), page = 0, sel = new Set(), allMatch = false, undo = null, list = [], rows = [];
const $ = (id) => document.getElementById(id);
const el = (tag, cls, text) => { const e = document.createElement(tag); if (cls) e.className = cls; if (text !== undefined) e.textContent = text; return e; };
const yen = (n) => n.toLocaleString('ja-JP'), ymd = (s) => s.slice(0, 10).replaceAll('-', '/');
const isSel = (no) => allMatch ? list.some((r) => r.no === no) : sel.has(no);
const ids = () => allMatch ? list.map((r) => r.no) : [...sel];
const clearSel = () => { sel = new Set(); allMatch = false; };
const opt = (sel_, items, first) => { sel_.replaceChildren(...[[first[0], first[1]]].concat(items).map(([v, t]) => { const o = el('option', null, t); o.value = v; return o; })); };
opt($('f-owner'), STAFF.map((s) => [s, s]).concat([['-', '未割当']]), ['', '全員']);
opt($('f-kind'), KINDS.map((k) => [k, k]), ['', 'すべて']);
opt($('f-st'), Object.entries(ST).map(([k, v]) => [k, v[1]]), ['', 'すべて']);
opt($('assignee'), STAFF.map((s) => [s, s]), ['', '選ぶ']);
function viewBtn(v) {
  const b = el('button', null, v.name); b.type = 'button'; b.dataset.id = v.id;
  b.append(el('small', null, d_count(v.f) + ' 件'), ...(v.def ? [el('small', null, '（既定）')] : []));
  b.setAttribute('aria-pressed', String(same(F, full(v.f))));
  b.addEventListener('click', () => { F = full(v.f); page = 0; clearSel(); render(); });
  return b;
}
const d_count = (f) => rows.filter((r) => match(r, full(f))).length;
function render(fi) {
  const fa = document.activeElement, fid = fa && fa.closest('#v-shared, #v-mine') ? fa.dataset.id : null;   // ビューのボタンを作り直すので、押したボタンの id を覚える
  rows = CASES.map(d);
  list = rows.filter((r) => match(r, F)).sort(cmp);
  const pages = Math.max(1, Math.ceil(list.length / PAGE)); page = Math.min(page, pages - 1);
  const view = rows.length ? list.slice(page * PAGE, (page + 1) * PAGE) : [];
  $('v-shared').replaceChildren($('v-shared').firstChild, ...SHARED.map(viewBtn));
  const keep = $('save-view'); $('v-mine').replaceChildren($('v-mine').firstChild, ...MINE.map(viewBtn), keep);
  const hit = SHARED.concat(MINE).find((v) => same(F, full(v.f)));
  $('viewline').textContent = hit ? 'ビュー: ' + hit.name + (SHARED.includes(hit) ? '（共有）' : '（自分用）') : 'ビュー: 保存していない条件';
  $('save-view').disabled = !!hit || !!F.ids;
  $('f-owner').value = F.owner; $('f-kind').value = F.kind; $('f-st').value = F.st; $('f-unpaid').checked = F.unpaid; $('f-today').checked = F.today;
  const chips = [['owner', F.owner && '担当: ' + (F.owner === '-' ? '未割当' : F.owner)], ['kind', F.kind && '工種: ' + F.kind], ['st', F.st && '対応状況: ' + (ST[F.st] || [])[1]],
    ['unpaid', F.unpaid && '未入金あり'], ['today', F.today && '今日対応'], ['ids', F.ids && '直前に処理できなかった案件: ' + F.ids.length + ' 件']].filter((c) => c[1]);
  $('fsum').textContent = '絞り込み（' + chips.length + ' 件の条件を適用中）';
  $('chips').replaceChildren(...chips.map(([k, t], i) => {
    const li = el('li'), b = el('button', 'x', '×'); b.type = 'button'; b.setAttribute('aria-label', t + ' を外す');
    b.addEventListener('click', () => { F = { ...F, [k]: BLANK[k] }; page = 0; clearSel(); render(i); }); li.append(el('span', null, t), b); return li;
  }));
  if (chips.length) { const all = el('button', 'link', '条件をすべて解除'); all.type = 'button'; all.addEventListener('click', () => { F = full({}); page = 0; clearSel(); render(-1); }); const li = el('li'); li.style.border = '0'; li.append(all); $('chips').append(li); }
  $('cap').replaceChildren(el('span', null, list.length + ' 件'), document.createTextNode('（条件に合う。全 ' + rows.length + ' 件）'));
  $('rows').replaceChildren(...view.map(row));
  const e = $('empty'); e.hidden = list.length > 0; e.replaceChildren(); $('tw').hidden = !rows.length;
  if (!list.length) {
    if (!rows.length) e.append(el('p', null, '案件はまだ登録されていない。'));
    else { e.append(el('p', null, '条件に合う案件は 0 件。別の条件を試すか、条件を解除する。')); const b = el('button', null, '条件をすべて解除'); b.type = 'button'; b.addEventListener('click', () => { F = full({}); render(-1); }); e.append(b); }
  }
  $('pager').hidden = pages < 2; $('pageno').textContent = (page + 1) + ' / ' + pages + ' ページ';
  $('prev').disabled = page === 0; $('next').disabled = page >= pages - 1;
  syncSel();
  if (fid) { const nb = [...document.querySelectorAll('#v-shared button, #v-mine button')].find((x) => x.dataset.id === fid); if (nb) nb.focus(); }   // 同じビューのボタンへ焦点を戻す
  if (fi !== undefined) { const bs = $('chips').querySelectorAll('button.x'); (bs[Math.min(fi, bs.length - 1)] || $('fsum')).focus(); }
}
function row(r) {
  const tr = el('tr'); tr.dataset.no = r.no;
  const sc = el('td', 'c-sel'), cb = el('input'); cb.type = 'checkbox'; cb.setAttribute('aria-label', r.no + ' を選択');
  cb.addEventListener('change', () => { if (allMatch) { sel = new Set(ids()); allMatch = false; } cb.checked ? sel.add(r.no) : sel.delete(r.no); syncSel(); });
  sc.append(cb);
  const th = el('th', 'c-case'); th.scope = 'row'; const box = el('div', 'case');
  box.append(el('span', 'case-no', r.no), el('span', 'cust', r.customer), Object.assign(el('div', 'title', r.title), { title: r.title })); th.append(box);
  const st = el('td'), b = el('span', 'st st-' + r.st); b.append(el('span', null, ST[r.st][0]), el('span', null, ST[r.st][1])); b.firstChild.setAttribute('aria-hidden', 'true'); st.append(b);
  const due = el('td', 'date');
  if (r.due) { const t = el('time', null, ymd(r.due)); t.dateTime = r.due; due.append(t, el('span', 'rel', r.diff < 0 ? (-r.diff) + ' 日超過' : r.diff === 0 ? '今日' : 'あと ' + r.diff + ' 日')); }
  else due.append(el('span', 'dash', '-'), el('span', 'sr', 'なし'));
  const ow = el('td', 'c-owner'); ow.append(r.owner || el('span', 'sr', '未設定'));
  const am = el('td', 'c-amount num'); r.amount === null ? am.append(el('span', 'sr', '未設定')) : am.append(yen(r.amount));
  const up = el('td', 'c-unpaid num'); r.unpaid === null ? up.append(el('span', 'dash', '-'), el('span', 'sr', 'なし')) : up.append(yen(r.unpaid));
  tr.append(sc, th, st, due, ow, am, up); return tr;
}
function syncSel() {
  const had = $('picked').contains(document.activeElement);   // 選択の案内の中のボタンを押した直後か（作り直しで焦点が body へ落ちるのを防ぐ）
  const pr = [...document.querySelectorAll('#rows tr')];
  pr.forEach((tr) => { const on = isSel(tr.dataset.no); tr.classList.toggle('is-selected', on); tr.querySelector('input').checked = on; });
  const k = pr.filter((tr) => isSel(tr.dataset.no)).length, all = $('all');
  all.checked = k > 0 && k === pr.length; all.indeterminate = k > 0 && k < pr.length;
  const n = ids().length, p = $('picked'); p.replaceChildren();
  document.querySelectorAll('#bulk button, #assignee').forEach((b) => { b.disabled = n === 0; });
  if (!n) { p.append('案件を選ぶと、担当の割り当てなどができる'); if (had) $('all').focus(); return; }   // 解除した後は見出しの選択チェックへ
  const link = (t, fn) => { const b = el('button', 'link', t); b.type = 'button'; b.disabled = false; b.addEventListener('click', fn); return b; };
  if (allMatch) p.append('条件に合う ' + list.length + ' 件すべてを選択中。', link('選択を解除', () => { clearSel(); syncSel(); }));
  else if (k === pr.length && list.length > pr.length && n === k) p.append('このページの ' + k + ' 件を選択中。', link('条件に合う ' + list.length + ' 件すべてを選ぶ', () => { allMatch = true; syncSel(); }), link('選択を解除', () => { clearSel(); syncSel(); }));
  else p.append(n + ' 件を選択中。', link('選択を解除', () => { clearSel(); syncSel(); }));
  if (had) p.querySelector('button').focus();   // 全件を選んだ後は、残っている「選択を解除」へ
}
$('all').addEventListener('change', (e) => {
  const nos = [...document.querySelectorAll('#rows tr')].map((tr) => tr.dataset.no);
  if (allMatch) { sel = new Set(ids()); allMatch = false; }
  nos.forEach((no) => e.target.checked ? sel.add(no) : sel.delete(no)); syncSel();   // 混在のとき押すと全選択
});
document.addEventListener('keydown', (e) => { if (e.key === 'Escape' && !$('dlg').open && ids().length && e.target.closest('#tw, #bulk')) { clearSel(); syncSel(); } });
[['f-owner', 'owner'], ['f-kind', 'kind'], ['f-st', 'st']].forEach(([id, k]) => $(id).addEventListener('change', (e) => { F = { ...F, [k]: e.target.value, ids: null }; page = 0; clearSel(); render(); }));
[['f-unpaid', 'unpaid'], ['f-today', 'today']].forEach(([id, k]) => $(id).addEventListener('change', (e) => { F = { ...F, [k]: e.target.checked, ids: null }; page = 0; clearSel(); render(); }));
$('prev').addEventListener('click', () => { page--; if (!allMatch) sel = new Set(); render(); $('cap').focus(); });
$('next').addEventListener('click', () => { page++; if (!allMatch) sel = new Set(); render(); $('cap').focus(); });
$('dlg-cancel').addEventListener('click', () => $('dlg').close('cancel'));
function ask(o) {   // 確認・入力のダイアログ。やめる・Esc は null を返す
  return new Promise((res) => {
    const dlg = $('dlg'); $('dlg-h').textContent = o.title; $('dlg-body').replaceChildren(...o.body);
    $('dlg-ok').textContent = o.ok; $('dlg-ok').className = o.danger ? 'danger' : '';
    dlg.addEventListener('close', () => res(dlg.returnValue === 'ok' ? ($('dlg-name') ? $('dlg-name').value.trim() : true) : null), { once: true });
    dlg.returnValue = ''; dlg.showModal(); (o.focus || $('dlg-cancel')).focus();
  });
}
$('save-view').addEventListener('click', async () => {
  const inp = el('input'); inp.type = 'text'; inp.id = 'dlg-name'; inp.required = true; inp.maxLength = 20;
  const lab = el('label', null, '名前（20 字まで）'); lab.append(inp);
  const name = await ask({ title: '現在の条件を自分用のビューに保存', ok: '保存', focus: inp, body: [lab, el('p', null, '共有のビューを作る・変えるのは管理者（柳瀬 結衣）だけ（置いた前提）。')] });
  if (!name) { $('save-view').focus(); return; }
  const v = { id: 'u' + MINE.length, name, f: { ...F } }; MINE.push(v); render(); document.querySelector('[data-id="' + v.id + '"]').focus();
});
const REASON = { assign: (r) => r.stage === '完了' ? '完了した案件は担当を変えられない' : null, extend: (r) => r.due ? null : '次の期限が無い案件（保留・完了）は期限を延ばせない' };
function show(msg, parts, undoFn) {
  const box = $('result'); box.hidden = false; box.replaceChildren(el('p', null, msg));
  if (undoFn) { const u = el('button', null, '元に戻す'); u.type = 'button'; u.addEventListener('click', () => { undoFn(); show('元に戻した。'); render(); $('cap').focus(); }); box.append(u); }
  if (parts && parts.length) {
    const ul = el('ul'); parts.forEach(([no, why]) => ul.append(el('li', null, no + '　' + why))); box.append(el('p', null, '処理できなかった案件'), ul);
    const b = el('button', null, '処理できなかった ' + parts.length + ' 件だけを表示'); b.type = 'button';
    b.addEventListener('click', () => { F = { ...full({}), ids: parts.map((p) => p[0]) }; page = 0; clearSel(); render(); $('cap').focus(); }); box.append(b);
  }
}
document.querySelectorAll('#bulk [data-op]').forEach((b) => b.addEventListener('click', async () => {
  const op = b.dataset.op, targets = ids().map((no) => CASES.find((c) => c.no === no)).map((c) => d(c));
  if (op === 'remove') {
    const ok = targets.filter((r) => !r.paid), ng = targets.filter((r) => r.paid);
    if (!ok.length) { show('削除できる案件が無い。入金のある案件は削除しない。'); return; }
    const body = [el('p', null, '削除した案件は元に戻せない。'), el('p', null, ok.map((r) => r.no).join('、'))];
    if (ng.length) body.push(el('p', null, '入金のある ' + ng.length + ' 件（' + ng.map((r) => r.no).join('、') + '）は削除しない。'));
    if (!(await ask({ title: ok.length + ' 件の案件を削除', ok: ok.length + ' 件を削除', danger: true, body }))) { b.focus(); return; }
    CASES = CASES.filter((c) => !ok.some((r) => r.no === c.no)); clearSel(); render(); $('cap').focus();
    show(ok.length + ' 件を削除した。元に戻せない。', ng.map((r) => [r.no, '入金があるため削除しない']), null); return;
  }
  const val = op === 'assign' ? $('assignee').value : null;
  if (op === 'assign' && !val) { show('割り当てる担当を選ぶ。'); $('assignee').focus(); return; }
  const before = list.length, done = [], fail = [];
  targets.forEach((r) => { const why = REASON[op](r); const c = CASES.find((x) => x.no === r.no); why ? fail.push([r.no, why]) : (done.push([c, op === 'assign' ? c.owner : c.due]), op === 'assign' ? c.owner = val : c.due = addDays(c.due, 7)); });
  clearSel(); render();
  const what = op === 'assign' ? done.length + ' 件の担当を ' + val + ' に割り当てた。' : done.length + ' 件の期限を 7 日延ばした。';
  show(what + (fail.length ? fail.length + ' 件は処理できなかった。' : '') + (list.length !== before ? '表示中の案件は ' + list.length + ' 件になった。' : ''), fail, done.length ? () => done.forEach(([c, prev]) => { op === 'assign' ? c.owner = prev : c.due = prev; }) : null);
  $('cap').focus();
}));
render();
</script>
</body>
</html>
```

- 表は `table`・`caption`・`th scope` で組み、一括操作と焦点の移動は `filters-views-bulk-actions.md` の `## 仕様` のとおり。選択は、行を作り直さずに状態だけを更新するので、チェックボックスの焦点が残る
- 新しい機能と、非対応のときの姿（対応状況は本 skill で照合していない）: `dialog` と `showModal`（非対応なら確認が出ず、削除が動かない。古いブラウザーでは使えない）、`line-clamp`（非対応なら全文）、`accent-color`、`clip-path`、`minmax(min(100%, 11rem), 1fr)`（古いブラウザーでは 1 列）、`replaceAll`・`replaceChildren`。`oklch()` などの新しい色の指定は使わない
- `hidden` 属性で出し入れする要素は、CSS の `display` の指定に負けないよう、全体の規則 `[hidden] { display: none !important; }` で隠す（`display: grid` や `display: flex` を持つ要素は、この規則が無いと `hidden` を付けても隠れない）
- 動きは使わない（`prefers-reduced-motion` の分岐は要らない）。取り消しの表示を消すタイマーも持たない。UI ライブラリの表の部品を使う場合は、先に `../references/library-defaults.md` の「既定値の台帳」の 10（並べ替え・支援技術）ほか、選択と一括操作に関わる項目を確かめる。見た目やコードは写さない
