# 例: 部品の動きの仕様書（頻度・目的・入り・出・縮小版）: コード断片

[component-motion-spec.md](../component-motion-spec.md) の「コード断片」の節を分けた。

4 つの部品の最小例。外部のライブラリ・フォント・計測は使わない。ここで書く値は「仕様」の表の写しで、長さは CSS の変数（Material Web の段階名）で持つ。

```html
<main class="page">
  <h1>在庫一覧</h1>
  <div class="toolbar" role="toolbar" aria-label="一覧の操作">
    <button class="btn" type="button" id="add">在庫を追加</button>
    <button class="btn btn-sub" type="button" id="save">変更を保存</button>
    <button class="btn btn-sub" type="button" id="sort" popovertarget="sort-menu" aria-haspopup="menu" aria-expanded="false">並べ替える</button>
    <span class="tip">
      <button class="btn btn-sub" type="button" aria-describedby="tip-sync">在庫を同期</button>
      <span class="tip-text" role="tooltip" id="tip-sync">最終同期 10:42 に完了</span>
    </span>
    <span class="tip">
      <button class="btn btn-sub" type="button" aria-describedby="tip-csv">CSV に書き出す</button>
      <span class="tip-text" role="tooltip" id="tip-csv">表示中の行を、すべて書き出す</span>
    </span>
  </div>
  <ul class="rows" id="rows">
    <li>養生テープ <span>在庫 24</span></li>
    <li>結束バンド <span>在庫 120</span></li>
    <li>梱包用の箱（中） <span>在庫 8</span></li>
  </ul>
</main>

<div id="sort-menu" class="menu" popover role="menu" aria-label="並べ方">
  <button type="button" class="menu-item" role="menuitemradio" aria-checked="true">名前順</button>
  <button type="button" class="menu-item" role="menuitemradio" aria-checked="false">在庫の少ない順</button>
  <button type="button" class="menu-item" role="menuitemradio" aria-checked="false">更新の新しい順</button>
</div>

<div id="toast" class="toast" popover="manual">
  <span id="toast-text"></span>
  <button type="button" class="toast-close" id="toast-close">閉じる</button>
</div>
<div id="live" class="vh" role="status"></div>   <!-- 常に存在する通知欄。トーストの文はここへ書く -->
```

```css
:root {
  color-scheme: light dark;
  --bg: #f1eafb; --surface: #e8dff4; --text: #261a33; --text-2: #4e4259;
  --accent: #7b2fc4; --on-accent: #ffffff; --line: #766a84;
  --tip-bg: #261a33; --tip-text: #ffffff;
  /* 長さは Material Web の段階名（S27・S28）。段階の選択は頻度で決める */
  --d-short2: 100ms; --d-short3: 150ms; --d-short4: 200ms; --d-medium1: 250ms;
  --ease-out: cubic-bezier(0, 0, 0, 1);       /* standard-decelerate（S29） */
}
@media (prefers-color-scheme: dark) {
  :root { --bg: #1a1422; --surface: #241c2f; --text: #f3eef8; --text-2: #c0b5cc;
          --accent: #d69af8; --on-accent: #1a1422; --line: #9a8da8;
          --tip-bg: #f3eef8; --tip-text: #1a1422; }
}
body { margin: 0; background: var(--bg); color: var(--text);
  font-family: system-ui, -apple-system, "Hiragino Sans", "Yu Gothic UI", "Noto Sans CJK JP", sans-serif; }
.page { max-width: 640px; margin: 0 auto; padding: 24px 16px 96px; overflow-x: clip; }   /* 見えないツールチップが横スクロールを作らないための保険。右端はここで切れる（place() が基準にする）*/
.vh { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }   /* 見えない通知欄 */
h1 { font-size: 24px; line-height: 32px; margin: 0 0 16px; }
.toolbar { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
.rows { list-style: none; margin: 0; padding: 0; background: var(--surface); border-radius: 8px; }
.rows li { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 4px 12px; padding: 12px 16px; border-top: 1px solid var(--line); overflow-wrap: anywhere; }   /* 長い品名は折り返し、在庫数が行からはみ出さない */
.rows li:first-child { border-top: 0; }
.rows span { color: var(--text-2); white-space: nowrap; }
:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }

/* ボタン: 押下は 100 ms で 0.97 まで縮む（S20・S35）。離すと戻る */
.btn { min-height: 44px; padding: 0 16px; border: 0; border-radius: 8px;
  background: var(--accent); color: var(--on-accent); font: inherit; font-weight: 600; cursor: pointer;
  transition: transform var(--d-short2) var(--ease-out), filter var(--d-short2) var(--ease-out); }
.btn-sub { background: var(--surface); color: var(--text); box-shadow: inset 0 0 0 1px var(--line); }
.btn:active { transform: scale(0.97); filter: brightness(0.92); }   /* 縮みと明るさ。動きを減らす設定では、明るさだけ残す */

/* ツールチップ: 最初は 500 ms 待ち、不透明度 150 ms。続き（data-warm）は遅延も動きも無し。
   WCAG 2.2 の 1.4.13（S167）の 3 条件: 出ている間はツールチップ自体もホバー対象（hoverable。ボタンとの 6 px の隙間は透明の橋で埋める）、
   Escape で、フォーカスもポインタも動かさずに消せる（dismissible。data-dismissed）、トリガーを外すか消すまで残る（persistent。タイマーで消さない）*/
.tip { position: relative; display: inline-block; }
.tip-text { position: absolute; z-index: 1; top: calc(100% + 6px); left: 0; width: max-content; max-width: min(240px, calc(100vw - 32px));
  padding: 6px 10px; border-radius: 6px; background: var(--tip-bg); color: var(--tip-text); font-size: 14px;
  opacity: 0; visibility: hidden;                                        /* 見えない間は、ポインタを受けない（隠れた領域が背後を塞がない）*/
  transition: opacity var(--d-short2) var(--ease-out), visibility 0s linear var(--d-short2); }   /* 出: 100 ms */
.tip-text::before { content: ""; position: absolute; left: 0; right: 0; top: -6px; height: 6px; }   /* 隙間を渡る間も、ホバーのまま */
.tip:is(:hover, :focus-within) .tip-text { opacity: 1; visibility: visible;
  transition: opacity var(--d-short3) var(--ease-out) 500ms, visibility 0s linear 500ms; }   /* 入り: 150 ms・最初は 500 ms 待つ（目安） */
.toolbar[data-warm] .tip:is(:hover, :focus-within) .tip-text { transition: none; }
.tip[data-dismissed] .tip-text, .toolbar[data-warm] .tip[data-dismissed] .tip-text { opacity: 0; visibility: hidden; transition: none; }   /* Escape で消した間 */

/* ドロップダウン（popover）: 入り 150 ms・出 100 ms。位置は JS が決める */
.menu { position: fixed; margin: 0; inset: auto; padding: 4px; border: 1px solid var(--line); border-radius: 8px;
  background: var(--surface); color: var(--text); min-width: 200px; max-width: calc(100vw - 16px);
  opacity: 0; translate: 0 -4px;
  transition: opacity var(--d-short2) var(--ease-out), translate var(--d-short2) var(--ease-out),
    display var(--d-short2) allow-discrete, overlay var(--d-short2) allow-discrete; }
.menu:popover-open { opacity: 1; translate: 0 0;
  transition: opacity var(--d-short3) var(--ease-out), translate var(--d-short3) var(--ease-out),
    display var(--d-short3) allow-discrete, overlay var(--d-short3) allow-discrete; }
@starting-style { .menu:popover-open { opacity: 0; translate: 0 -4px; } }
.menu[data-input="keyboard"], .menu[data-input="keyboard"]:popover-open { transition: none; }   /* 仕様の選択（S33）*/
.menu-item { display: block; width: 100%; min-height: 44px; padding: 0 12px; border: 0; border-radius: 6px;
  background: transparent; color: var(--text); font: inherit; text-align: left; cursor: pointer; }
.menu-item:hover { background: var(--bg); }
.menu-item[aria-checked="true"]::before { content: "✓ "; }

/* トースト: 入り 250 ms（不透明度と 8 px 上へ）・出 200 ms */
.toast { position: fixed; margin: 0 auto; inset: auto 16px 24px 16px; width: max-content; max-width: calc(100vw - 32px); translate: 0 8px;
  padding: 10px 12px 10px 16px; border: 0; border-radius: 8px; background: var(--tip-bg); color: var(--tip-text);
  align-items: center; gap: 12px; opacity: 0;
  transition: opacity var(--d-short4) var(--ease-out), translate var(--d-short4) var(--ease-out),
    display var(--d-short4) allow-discrete, overlay var(--d-short4) allow-discrete; }
.toast:popover-open { display: flex; opacity: 1; translate: 0 0;      /* display は開いた間だけ。閉じたトーストが残らない */
  transition: opacity var(--d-medium1) var(--ease-out), translate var(--d-medium1) var(--ease-out),
    display var(--d-medium1) allow-discrete, overlay var(--d-medium1) allow-discrete; }
@starting-style { .toast:popover-open { opacity: 0; translate: 0 8px; } }
.toast-close { min-height: 44px; padding: 0 12px; border: 1px solid currentColor; border-radius: 6px;
  background: transparent; color: inherit; font: inherit; cursor: pointer; }

/* 閉じる遷移の間（display・overlay の allow-discrete で top layer に残る）も、閉じた popover と ::backdrop はポインタを受けない。
   開閉ボタンやページを塞がない。[popover] で絞るのは、非対応の姿（属性が無い要素）を巻き込まないため */
.menu[popover]:not(:popover-open), .toast[popover]:not(:popover-open),
.menu[popover]:not(:popover-open)::backdrop, .toast[popover]:not(:popover-open)::backdrop { pointer-events: none; }

/* Popover API に非対応のとき（JS が no-popover を付ける）: 動きなしで出す */
.menu[hidden], .toast[hidden] { display: none; }
.no-popover .menu:not([hidden]) { opacity: 1; translate: 0 0; }
.no-popover .toast:not([hidden]) { display: flex; opacity: 1; translate: 0 0; }

/* 動きを減らす設定: 位置・拡大縮小をやめ、不透明度だけにする */
@media (prefers-reduced-motion: reduce) {
  .btn { transition: none; }
  .btn:active { transform: none; }
  .menu, .menu:popover-open, .toast, .toast:popover-open { translate: none; }
  @starting-style { .menu:popover-open, .toast:popover-open { translate: none; } }
}
```

```js
/* 連打対策（スクリプトを持つ 4 例で共通）: 時間で押下を捨てず、キーの押しっぱなしと、同じ位置の 2 回目以降のクリックだけを無視する */
const actionable = (t) => t.closest && t.closest('button, a[href], label, input[type="checkbox"]');   // label（とその子）も対象。label の既定動作が作る checkbox の click（detail が 0）を、label の段階で止める
document.addEventListener('keydown', (e) => { if (e.repeat && (e.key === 'Enter' || e.key === ' ') && actionable(e.target)) e.preventDefault(); }, true);
document.addEventListener('click', (e) => { if (e.detail > 1 && actionable(e.target)) { e.preventDefault(); e.stopImmediatePropagation(); } }, true);
document.addEventListener('mousedown', (e) => { if (e.detail > 1 && actionable(e.target)) e.preventDefault(); }, true);   // 2 回目の押下で、フォーカスを動かさない（行が上がってきて、別の削除へ移るのを防ぐ）

const hasPopover = 'popover' in HTMLElement.prototype;       // 非対応なら hidden の切り替えで同じ機能を保つ
const menu = document.getElementById('sort-menu');
const sort = document.getElementById('sort');
const toast = document.getElementById('toast');
const live = document.getElementById('live');
const items = [...menu.querySelectorAll('.menu-item')];
let toastTimer, toastFrom = null;                              // toastFrom: トーストを出したときにフォーカスがあった要素
if (!hasPopover) { document.documentElement.classList.add('no-popover'); menu.hidden = true; toast.hidden = true; }

/* メニュー: 位置をボタンの下に置く。キーボードで開いたときは動きを付けない（detail が 0 のクリック）。開いたら先頭の項目へフォーカスする */
sort.addEventListener('click', (e) => { menu.dataset.input = e.detail === 0 ? 'keyboard' : 'pointer'; });
function placeMenu() {
  const r = sort.getBoundingClientRect();
  menu.style.top = (r.bottom + 4) + 'px';
  menu.style.left = Math.max(8, Math.min(r.left, innerWidth - 216)) + 'px';             // 画面の端からはみ出さない（幅 200 px + 余白）
}
function onOpenChange(open) {                                 // 開閉の状態を、起点のボタンへ伝える。開いたら、先頭の項目へ
  sort.setAttribute('aria-expanded', String(open));
  if (open) items[0].focus({ preventScroll: true });
}
menu.addEventListener('beforetoggle', (e) => { if (e.newState === 'open') placeMenu(); });
const lost = () => document.activeElement === document.body;   // フォーカスが行き場を失った（何も無い所のクリックなど）。別のボタンにあるなら、奪わない
if (hasPopover) menu.addEventListener('toggle', (e) => {
  onOpenChange(e.newState === 'open');
  if (e.newState === 'closed' && lost()) sort.focus({ preventScroll: true });
});
function closeMenu() {                                        // 閉じる処理は 1 か所。メニューの中にフォーカスがあれば、起点のボタンへ戻す
  const inside = menu.contains(document.activeElement);
  if (hasPopover) { if (menu.matches(':popover-open')) menu.hidePopover(); } else { menu.hidden = true; onOpenChange(false); }
  if (inside || lost()) sort.focus({ preventScroll: true });
}
if (!hasPopover) {                                            // 非対応: 開閉・Escape・外側のクリックを自前で持つ
  sort.addEventListener('click', () => { if (menu.hidden) { placeMenu(); menu.hidden = false; onOpenChange(true); } else closeMenu(); });
  document.addEventListener('keydown', (e) => { if (e.key === 'Escape' && !menu.hidden) closeMenu(); });
  document.addEventListener('click', (e) => { if (!menu.hidden && !menu.contains(e.target) && !sort.contains(e.target)) closeMenu(); });
}
menu.addEventListener('click', (e) => {                       // 項目を選んだら、選択を印（aria-checked）で示して閉じる。並べ替えの処理は、この例の範囲外
  const it = e.target.closest('.menu-item'); if (!it) return;
  items.forEach((x) => x.setAttribute('aria-checked', String(x === it)));
  closeMenu();
});
menu.addEventListener('mousedown', (e) => { if (!e.target.closest('.menu-item')) e.preventDefault(); });   // 余白・枠の押下で、フォーカスを body へ落とさない（閉じない）
menu.addEventListener('focusout', (e) => {                    // フォーカスがメニューの外へ出たら閉じる（Tab で抜けたとき）。フォーカスは奪わない
  if (e.relatedTarget && menu.contains(e.relatedTarget)) return;
  if (!document.hasFocus()) return;                           // ウィンドウを離れただけなら、閉じない
  if (hasPopover) { if (menu.matches(':popover-open')) menu.hidePopover(); } else if (!menu.hidden) { menu.hidden = true; onOpenChange(false); }
  if (!e.relatedTarget) setTimeout(() => { if (lost()) sort.focus({ preventScroll: true }); }, 0);   // 行き場が無いときだけ、起点へ戻す
});
menu.addEventListener('keydown', (e) => {                     // 矢印キー・Home・End で項目を移る
  const i = items.indexOf(document.activeElement); let n = -1;
  if (e.key === 'ArrowDown') n = (i + 1) % items.length; else if (e.key === 'ArrowUp') n = (i - 1 + items.length) % items.length;
  else if (e.key === 'Home') n = 0; else if (e.key === 'End') n = items.length - 1;
  if (n >= 0) { e.preventDefault(); items[n].focus(); }
});

/* ツールチップ: 画面の端からはみ出さない位置に寄せる。最初の表示が済んだら暖機（data-warm）、離れて 300 ms で解除（目安） */
const bar = document.querySelector('.toolbar'), page = document.querySelector('.page');
let showTimer, coolTimer;
for (const tip of bar.querySelectorAll('.tip')) {
  const text = tip.querySelector('.tip-text');
  const place = () => {
    const r = tip.getBoundingClientRect();
    const edge = Math.min(innerWidth, page.getBoundingClientRect().right) - 8;           // 右端は、画面ではなく、切れる .page の端を基準にする
    text.style.left = Math.min(0, edge - r.left - text.offsetWidth) + 'px';
  };
  const on = () => { place(); clearTimeout(coolTimer); showTimer = setTimeout(() => { bar.dataset.warm = ''; }, 650); };   // 遅延 500 ms + 入り 150 ms が済んでから暖機する
  const off = () => { clearTimeout(showTimer); coolTimer = setTimeout(() => { delete bar.dataset.warm; }, 300); };
  const rearm = () => { if (!tip.matches(':hover, :focus-within')) delete tip.dataset.dismissed; };   // いったん離れたら、消した状態を解く
  tip.addEventListener('mouseenter', on); tip.addEventListener('mouseleave', () => { off(); rearm(); });
  tip.addEventListener('focusin', on); tip.addEventListener('focusout', () => { off(); setTimeout(rearm, 0); });
}
document.addEventListener('keydown', (e) => {                 // Escape: ポインタもフォーカスも動かさずに、出ているツールチップを消す（S167）
  if (e.key !== 'Escape') return;
  for (const tip of bar.querySelectorAll('.tip')) if (tip.matches(':hover, :focus-within')) tip.dataset.dismissed = '';
});

/* トースト: 6 秒で自動で消える（目安）。閉じるボタンで即座に消せる */
function showToast(text) {
  document.getElementById('toast-text').textContent = text;
  if (!toast.contains(document.activeElement)) toastFrom = document.activeElement;
  clearTimeout(toastTimer);
  if (hasPopover) { if (!toast.matches(':popover-open')) toast.showPopover(); } else { toast.hidden = false; }
  toastTimer = setTimeout(hideToast, 6000);
  live.textContent = '';                                       // 通知欄は常に存在する。出した後に文を書くと、同じ文でも読み上げられる
  requestAnimationFrame(() => { live.textContent = text; });
}
function hideToast() {
  clearTimeout(toastTimer);
  const inside = toast.contains(document.activeElement);       // 閉じるボタンにフォーカスがあったら、出す前の要素へ戻す
  if (hasPopover) { if (toast.matches(':popover-open')) toast.hidePopover(); } else { toast.hidden = true; }
  if (inside && toastFrom && document.contains(toastFrom)) toastFrom.focus({ preventScroll: true });
}
let dirty = false;                                            // 変更があるときだけ、保存したと伝える
document.getElementById('add').addEventListener('click', () => {
  const li = document.createElement('li'); li.append('新しい在庫 ', Object.assign(document.createElement('span'), { textContent: '在庫 0' }));
  document.getElementById('rows').append(li); dirty = true;
});
document.getElementById('save').addEventListener('click', () => {
  showToast(dirty ? '変更を保存しました' : '保存する変更はありません'); dirty = false;
});
document.getElementById('toast-close').addEventListener('click', hideToast);
```

試作のため、スクリプトはインラインで書いてよい。本番では外部ファイルにするか、CSP の nonce を付ける。
