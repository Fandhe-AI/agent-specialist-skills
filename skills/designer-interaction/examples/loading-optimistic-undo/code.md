# 例: 読み込み・楽観的更新・取り消し（スケルトンの出し分け・巻き戻し・Undo）: コード断片

[loading-optimistic-undo.md](../loading-optimistic-undo.md) の「コード断片」の節を分けた。

タスクの一覧と 3 つの操作の最小例。通信は擬似で、URL のハッシュで待ち時間と失敗を指定できる（例: `#latency=1200&fail=complete:3`）。外部のライブラリ・フォント・計測は使わない。行の内容は `textContent` で入れる（HTML を組み立てない）。

```html
<main class="page">
  <h1 id="page-title" tabindex="-1">今日のタスク</h1>
  <div class="undo-slot">                                          <!-- 一覧の上。実物と見えない控えを重ね、空のときも最大の内容の高さを確保する -->
    <div id="undo" class="undo" role="status" tabindex="-1"></div>
    <div class="undo undo-ghost" aria-hidden="true"><span class="undo-text">「<span class="undo-title">&nbsp;</span>」を削除しました。（Ctrl+Z でも戻せる）</span><span class="link">元に戻す</span></div>
  </div>
  <ul id="list" class="list" aria-busy="false"></ul>
  <div id="state" class="state" hidden></div>
  <div id="msg" class="msg" role="status"></div>
</main>
```

```css
:root {
  color-scheme: light dark;
  --bg: #f1eafb; --surface: #e8dff4; --text: #261a33; --text-2: #4e4259; --accent: #7b2fc4; --on-accent: #ffffff;
  --line: #766a84; --error: #b3261e; --skel: #d3c8e0; --flash: #e0d2f8;
}
@media (prefers-color-scheme: dark) {
  :root { --bg: #1a1422; --surface: #241c2f; --text: #f3eef8; --text-2: #c0b5cc; --accent: #d69af8; --on-accent: #1a1422;
          --line: #9a8da8; --error: #ff8a80; --skel: #3e3449; --flash: #3b2a63; }
}
body { margin: 0; background: var(--bg); color: var(--text);
  font-family: system-ui, -apple-system, "Hiragino Sans", "Yu Gothic UI", "Noto Sans CJK JP", sans-serif; }
.page { max-width: 560px; margin: 0 auto; padding: 24px 16px 64px; }
h1 { font-size: 24px; line-height: 32px; margin: 0 0 16px; }
:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
.list { list-style: none; margin: 0; padding: 0; border: 1px solid var(--line); border-radius: 8px; background: var(--surface); }
.row { display: flex; flex-wrap: wrap; align-items: center; gap: 4px 12px; min-height: 56px; box-sizing: border-box; padding: 5px 12px;
  border-top: 1px solid var(--line); }
.row:first-child { border-top: 0; }
.row label, .skel-label { display: flex; align-items: center; gap: 12px; flex: 1 1 0; min-width: 0; min-height: 44px; }
.row input[type="checkbox"] { width: 24px; height: 24px; flex: none; accent-color: var(--accent); }
.title { min-width: 0; overflow-wrap: anywhere; }                       /* 長い題は折り返す（省略記号で切らない）*/
.done .title { color: var(--text-2); text-decoration: line-through; }
.row-error { flex-basis: 100%; margin: 0 0 6px 36px; color: var(--error); font-size: 14px; }
.btn { min-height: 44px; padding: 0 12px; border: 1px solid var(--line); border-radius: 8px; background: var(--bg); color: var(--text); font: inherit; cursor: pointer; }
.btn-main { border-color: var(--accent); background: var(--accent); color: var(--on-accent); font-weight: 600; }
.link { min-height: 44px; padding: 0 4px; border: 0; background: none; color: var(--accent); font: inherit; text-decoration: underline; cursor: pointer; }
.row-error .link { min-width: 10em; text-align: left; }                  /* 文言が替わっても、同じ大きさ（「再試行しています…」が入る幅。14 px の文字で 140 px）*/
.link[aria-disabled="true"] { color: var(--text-2); text-decoration: none; cursor: default; }

/* 骨組み: 最終の行と同じ構造（.row・ラベル・題・ボタン）で組み、骨組み専用の高さの値は持たない。文字を大きくしても、1 行の題なら最終の行と同じ高さになる。動きは無し */
.skeleton { pointer-events: none; }
.skel-box { width: 24px; height: 24px; border-radius: 50%; background: var(--skel); flex: none; }
.skel-label .title { flex: 1 1 0; }
.skel-bar { display: inline-block; vertical-align: middle; width: 70%; height: 0.875em; border-radius: 0.4375em; background: var(--skel); }   /* 行の高さは題の 1 行（行ボックス）が決める */
.skel-btn { box-sizing: border-box; visibility: hidden; }                /* 「削除」（button は border-box）と同じ大きさだけ確保する（見えない） */

.state { padding: 24px 16px; text-align: center; border: 1px solid var(--line); border-radius: 8px; background: var(--surface); }
.state p { margin: 0 0 12px; }
.undo-slot { display: grid; margin: 0 0 8px; }                          /* 実物（#undo）と見えない控えを同じ枠に重ねる。枠の高さは、最大の内容を入れた控えで決まる */
.undo-slot > * { grid-area: 1 / 1; }
.undo { display: grid; grid-template-columns: minmax(0, 1fr) auto; align-items: center; gap: 0 12px; line-height: 1.7; }   /* 取り消しの領域。通常の通知とは別。枠いっぱいに伸び、ボタンは右の列の中央に固定（文の長さで動かない）*/
.undo-ghost { visibility: hidden; pointer-events: none; }                /* 控え: 見えず、押せず、読み上げに入らない想定（aria-hidden。実機では未確認）。文言と並びは「元に戻す」を出した状態と同じ */
.undo-ghost .undo-title { width: min(10em, 100%); }                      /* 題は最大の幅（省略記号が出る幅。欄より広くならない）で数える */
@media (max-width: 14em) {                                               /* 文字が大きく幅が狭い（em なので、文字の拡大で効く）: 文の下にボタンを置き、確保する高さを減らす */
  .undo { grid-template-columns: minmax(0, 1fr); grid-template-rows: 1fr auto; align-items: start; }   /* ボタンの行は枠の下端に固定。文の行数が変わっても、ボタンは動かない */
  .undo .link { justify-self: start; }
}
.undo-text { grid-column: 1; }
.undo-title { display: inline-block; max-width: min(10em, 100%); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; vertical-align: bottom; }   /* 長い題でも行数が増えない */
.msg { min-height: 56px; margin-top: 8px; padding: 4px 0; color: var(--text); overflow-wrap: anywhere; }   /* 改行できない長い題も折り返し、横にはみ出さない */

/* 復元した行の強調: 背景を 1.2 秒かけて戻す。動きを減らす設定では、同じ長さだけ静的に付ける */
@keyframes flash { from { background: var(--flash); } to { background: transparent; } }
.restored { animation: flash 1.2s ease-out; }
@media (prefers-reduced-motion: reduce) {
  .restored { animation: none; background: var(--flash); }
}
```

```js
/* 連打対策（スクリプトを持つ 4 例で共通）: 時間で押下を捨てず、キーの押しっぱなしと、同じ位置の 2 回目以降のクリックだけを無視する */
const actionable = (t) => t.closest && t.closest('button, a[href], label, input[type="checkbox"]');   // label（とその子）も対象。label の既定動作が作る checkbox の click（detail が 0）を、label の段階で止める
document.addEventListener('keydown', (e) => { if (e.repeat && (e.key === 'Enter' || e.key === ' ') && actionable(e.target)) e.preventDefault(); }, true);
document.addEventListener('click', (e) => { if (e.detail > 1 && actionable(e.target)) { e.preventDefault(); e.stopImmediatePropagation(); } }, true);
document.addEventListener('mousedown', (e) => { if (e.detail > 1 && actionable(e.target)) e.preventDefault(); }, true);   // 2 回目の押下で、フォーカスを動かさない（行が上がってきて、別の削除へ移るのを防ぐ）

const params = new URLSearchParams(location.hash.slice(1));
const clamp = (v, min, max, d) => {                                // 未指定（null・空）は、必ず既定値 d にする
  if (v === null || v.trim() === '') return d;
  const n = Number(v); return Number.isFinite(n) ? Math.min(max, Math.max(min, n)) : d;
};
const LATENCY = clamp(params.get('latency'), 0, 10000, 300);     // 擬似の通信時間（ms）
const UNDO_MS = clamp(params.get('undo'), 500, 15000, 6000);     // Undo の猶予（目安）
const SHOW_DELAY = clamp(params.get('delay'), 0, 5000, 200), MIN_VISIBLE = 400;   // 骨組みの出し始めと最短（S49 の範囲内の目安）。1000 にすると S106 に厳密
const fails = new Set((params.get('fail') || '').split(',').filter(Boolean));   // 例: load,complete:3,delete:1（各 1 回だけ失敗）
const SEED = [[1, '請求書を確認する'], [2, '会議の資料を送る'], [3, '備品を発注する'], [4, '週報を書く']];

const list = document.getElementById('list'), stateBox = document.getElementById('state'), msg = document.getElementById('msg'), undoBox = document.getElementById('undo');
const FLASH_MS = 1200;                                           // 復元した行の強調の長さ（目安）
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
let tasks = [], pendings = [], gen = 0;                          // pendings: 猶予中・確定中の削除（1 件ごと）。gen: 読み込みの世代

function api(op, id) {                                            // 擬似のサーバー
  const key = op === 'load' ? 'load' : `${op}:${id}`;
  return sleep(LATENCY).then(() => {
    if (fails.delete(key)) throw new Error('fail');
    return op === 'load' ? SEED.map(([i, t]) => ({ id: i, title: t, done: false, v: 0, order: i })) : null;
  });
}
function say(text) { msg.textContent = text; }                  // 通常の通知（S100）。取り消しの領域には触れない
function renderUndo() {                                           // 取り消しの領域。猶予中の最新の削除だけに「元に戻す」を出す
  const wait = pendings.filter((p) => p.state === 'wait').pop(), send = pendings.filter((p) => p.state === 'sending').pop();
  const key = wait ? 'w' + wait.t.id : send ? 's' + send.t.id : '';
  if (undoBox.dataset.key === key) return;                        // 表示が同じなら作り直さない（フォーカス中のボタンを消さない）
  const hadFocus = undoBox.contains(document.activeElement);
  undoBox.dataset.key = key; undoBox.replaceChildren();
  const named = (t, tail) => el('span', { className: 'undo-text' }, '「', el('span', { className: 'undo-title', textContent: t.title }), `」${tail}`);
  if (wait) {
    const b = el('button', { type: 'button', className: 'link', textContent: '元に戻す' }); b.addEventListener('click', undo);
    undoBox.append(named(wait.t, 'を削除しました。（Ctrl+Z でも戻せる）'), b);
  } else if (send) undoBox.append(named(send.t, 'の削除を確定しています。'));   // 戻せなくなったら、ボタンを外す
  if (hadFocus) (undoBox.querySelector('button') || undoBox).focus({ preventScroll: true });   // 作り直した後も、フォーカスを失わない
}
function flash(t) {                                               // 強調の期限を、行でなく状態（t.flash）として持つ
  t.flash = performance.now();
  setTimeout(() => {
    if (performance.now() - t.flash < FLASH_MS - 5) return;       // 新しく強調し直した。そちらのタイマーに任せる
    t.flash = 0; const r = list.querySelector(`[data-id="${CSS.escape(String(t.id))}"]`); if (r) r.classList.remove('restored');
  }, FLASH_MS);
}
function el(tag, props, ...kids) { const e = Object.assign(document.createElement(tag), props); e.append(...kids); return e; }

function showSkeleton() {                                         // 最終の行と同じ構造で組む（高さは CSS が決める）。フォーカスできる要素は置かない
  list.replaceChildren(...[0, 1, 2, 3].map(() => {
    const li = el('li', { className: 'row skeleton' },
      el('div', { className: 'skel-label' }, el('span', { className: 'skel-box' }), el('span', { className: 'title' }, el('span', { className: 'skel-bar' }))),
      el('span', { className: 'btn skel-btn', textContent: '削除' }));
    li.setAttribute('aria-hidden', 'true'); return li;
  }));
  list.setAttribute('aria-busy', 'true');
}
function focusAt(at) {                                            // 同じ行の同じ操作へ。無ければ、同じ行のチェック → 一覧の先頭のチェック（削除へは移さない）
  const row = list.querySelector(`[data-id="${CSS.escape(at.id)}"]`);
  const n = (row && (row.querySelector(`[data-action="${at.action}"]`) || row.querySelector('[data-action="toggle"]'))) || list.querySelector('[data-action="toggle"]');
  if (n) n.focus();
}
function render(restoreFocus = true) {                             // restoreFocus が偽なら、呼び出し側がフォーカスを置く（二重に移さない）
  const f = document.activeElement, row0 = list.contains(f) && f.closest('[data-id]');          // 描き直しでフォーカスを失わない
  const inState = stateBox.contains(f);                           // 空・エラーの枠の中（隠すと、フォーカスが消える）
  const keep = row0 && f.dataset.action ? { id: row0.dataset.id, action: f.dataset.action } : null;   // どの行の、どの操作か（要素の種類ではない）
  list.setAttribute('aria-busy', 'false'); stateBox.hidden = true; list.hidden = tasks.length === 0;
  list.replaceChildren(...tasks.map((t) => {
    const box = el('input', { type: 'checkbox', checked: t.done }); box.dataset.action = 'toggle';
    box.addEventListener('change', () => setDone(t, box.checked));
    const del = el('button', { type: 'button', className: 'btn', textContent: '削除' });
    del.dataset.action = 'delete'; del.setAttribute('aria-label', `「${t.title}」を削除`); del.addEventListener('click', () => remove(t));
    const left = t.flash ? FLASH_MS - (performance.now() - t.flash) : 0;     // 描き直しても、強調の残りの時間を引き継ぐ
    const row = el('li', { className: 'row' + (t.done ? ' done' : '') + (left > 0 ? ' restored' : '') },
      el('label', {}, box, el('span', { className: 'title', textContent: t.title })), del);
    row.dataset.id = t.id;
    if (left > 0) row.style.animationDelay = (left - FLASH_MS) + 'ms';       // 負の遅延で、途中から続ける
    if (t.error) {
      const p = el('p', { className: 'row-error' }, t.error, ' ');
      const retry = el('button', { type: 'button', className: 'link', textContent: t.retry ? '再試行しています…' : 'もう一度試す' });   // 再試行中も、同じボタン要素のまま（位置・大きさ・フォーカスを保つ）
      retry.dataset.action = 'retry'; if (t.retry) retry.setAttribute('aria-disabled', 'true');       // disabled 属性は使わない（フォーカスが外れる）
      retry.addEventListener('click', () => { if (t.retry) return; t.retry = true; setDone(t, !t.done); });   // 再試行中の押下・Enter は、何もしない
      p.append(retry); row.append(p);
    }
    return row;
  }));
  if (keep && restoreFocus) focusAt(keep);
  if (inState && tasks.length) (list.querySelector('.restored input') || list.querySelector('[data-action="toggle"]')).focus();   // 空の枠を隠したら、戻った行へ
  if (!tasks.length) {
    showState('タスクはありません。', 'サンプルを読み込み直す', load);
    if (keep && restoreFocus) stateBox.querySelector('button').focus();   // 行が無くなったら、フォーカスを次の操作へ移す
  }
}
function showState(text, label, action) {
  const had = stateBox.contains(document.activeElement);          // 枠を作り直しても、フォーカスを失わない
  stateBox.replaceChildren(el('p', { textContent: text }), Object.assign(el('button', { type: 'button', className: 'btn btn-main', textContent: label }),
    { onclick: action }));
  stateBox.hidden = false;
  if (had) stateBox.querySelector('button').focus();
}

async function load() {                                           // 待ちの秒数に合う見せ方（S106・S49）
  const mine = ++gen;                                             // 世代を進め、前の削除のタイマーと通信の結果を無効にする
  pendings.forEach((p) => clearTimeout(p.timer)); pendings = []; renderUndo();
  const hadFocus = stateBox.contains(document.activeElement);     // 再試行のボタンを押した後も、フォーカスを失わない
  const heading = document.getElementById('page-title');
  msg.textContent = ''; stateBox.hidden = true; list.hidden = false;
  if (hadFocus) heading.focus({ preventScroll: true });           // 待つ間は、見出しに置く（枠を隠してフォーカスを body に落とさない）
  let shownAt = 0;
  const timer = setTimeout(() => { if (mine === gen) { showSkeleton(); shownAt = performance.now(); } }, SHOW_DELAY);
  let loaded = null;
  try { loaded = await api('load'); } catch { /* 下で扱う */ }
  clearTimeout(timer);
  if (shownAt) await sleep(Math.max(0, MIN_VISIBLE - (performance.now() - shownAt)));   // 出したなら、最短の時間は見せる
  if (mine !== gen) return;                                       // 読み込みが重なったら、古い結果は捨てる
  const stillHere = hadFocus && document.activeElement === heading;   // 待つ間に利用者が別へ移したなら、奪わない
  if (loaded) {
    tasks = loaded; render(); say(`${tasks.length} 件のタスクを読み込みました。`);       // 完了も通知する（S100）
    if (stillHere) list.querySelector('[data-action="toggle"]').focus();
    return;
  }
  list.replaceChildren(); list.setAttribute('aria-busy', 'false'); list.hidden = true;
  showState('タスクを読み込めませんでした。', 'もう一度試す', load);
  say('タスクを読み込めませんでした。', false);                    // 通知（S100）。フォーカスは再試行のボタンへ
  if (stillHere) stateBox.querySelector('button').focus();
}

async function setDone(t, done) {                                 // 楽観的更新: 先に反映し、失敗したら戻す（S50）
  const v = ++t.v, g = gen; t.done = done; t.error = t.retry ? t.error : null; render();
  say(done ? `「${t.title}」を完了にしました` + (tasks.every((x) => x.done) ? '。すべてのタスクが完了しました' : '') : `「${t.title}」を未完了に戻しました`);
  try {
    await api('complete', t.id);
    if (g === gen && t.v === v && t.retry) { t.retry = false; t.error = null; render(); }   // 再試行が通ったら、エラーの行を外す
  } catch {
    if (g !== gen || t.v !== v) return;                           // 読み込み直した・新しい操作がある。古い失敗では戻さない
    t.retry = false; t.done = !done;
    if (!tasks.includes(t)) return;                              // 削除済みの行は、巻き戻しだけで、通知しない
    t.error = `「${t.title}」を${done ? '完了にできませんでした。' : '未完了に戻せませんでした。'}`; render();
    say(t.error);
  }
}

function remove(t) {                                              // 確認でなく取り消しで守る（S115・S51）
  const index = tasks.indexOf(t); tasks.splice(index, 1);
  const p = { t, gen, state: 'wait', timer: setTimeout(() => commit(p), UNDO_MS) };   // 削除ごとに猶予を持つ
  pendings.push(p); render(false); renderUndo();
  const next = list.querySelectorAll('input[type="checkbox"]')[index] || list.querySelector('input[type="checkbox"]') || stateBox.querySelector('button');
  if (next) next.focus();                                         // 削除した行の次の行のチェックへ（0 件なら空の枠のボタンへ）。削除ボタンへは移さない
}
const drop = (p) => { pendings = pendings.filter((x) => x !== p); };
function restore(t) {                                             // 元の順番の値で位置を決める（配列の添字は、他の削除で変わる）
  const i = tasks.findIndex((x) => x.order > t.order); tasks.splice(i < 0 ? tasks.length : i, 0, t);
}
async function commit(p) {
  if (p.gen !== gen || p.state !== 'wait') return;
  p.state = 'sending'; renderUndo();                              // 猶予が終わった時点で、元に戻すを外す
  try { await api('delete', p.t.id); } catch {
    if (p.gen !== gen) return;
    drop(p); restore(p.t); flash(p.t); render(); renderUndo(); say(`「${p.t.title}」を削除できませんでした。元の位置に戻しました。`); return;
  }
  if (p.gen !== gen) return;
  drop(p); renderUndo(); say(`「${p.t.title}」の削除を確定しました。`);
}
function undo() {                                                 // 猶予中の最新の削除を戻す
  const p = pendings.filter((x) => x.state === 'wait').pop(); if (!p) return;
  clearTimeout(p.timer); drop(p); restore(p.t); flash(p.t); render(); renderUndo();   // 同じ位置に戻し、強調する（S72）
  say(`「${p.t.title}」を元に戻しました`);
  list.querySelector(`[data-id="${CSS.escape(String(p.t.id))}"] input`).focus();
}
addEventListener('keydown', (e) => {                              // テキスト入力の Ctrl+Z（入力の取り消し）は奪わない
  const typing = document.activeElement.matches('textarea, input:not([type="checkbox"])');
  if ((e.ctrlKey || e.metaKey) && !e.shiftKey && !e.altKey && !e.repeat && e.key.toLowerCase() === 'z' && pendings.some((p) => p.state === 'wait') && !typing) { e.preventDefault(); undo(); }
});
load();
```

試作のため、スクリプトはインラインで書いてよい。本番では外部ファイルにするか、CSP の nonce を付ける。
