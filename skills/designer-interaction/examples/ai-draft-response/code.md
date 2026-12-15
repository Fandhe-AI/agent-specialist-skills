# 例: AI 下書きの応答画面（待ち・停止・採用・取り消し・自動スクロールしない）: コード断片

[ai-draft-response.md](../ai-draft-response.md) の「コード断片」の節を分けた。

状態を持つ最小の例。応答は擬似で、URL のハッシュで速さと失敗を指定できる（例: `#tick=20&think=300&fail=1`）。外部のライブラリ・フォント・計測は使わない。`scrollTo` や `scrollIntoView` を呼ばない。

```html
<main class="page">
  <h1>返信を書く</h1>
  <section class="mail" aria-label="受信したメール">
    <p class="meta">営業部 山本 ・ 来週の打ち合わせの日程について</p>
    <p>来週の打ち合わせですが、火曜と木曜のどちらが都合がよいでしょうか。</p>
  </section>

  <section class="ai" aria-labelledby="ai-title">
    <h2 id="ai-title">下書きを作る</h2>
    <p class="note">返信の下書きを作ります。この画面から送信はしません。</p>
    <p class="note">内容が正しいとは限りません。使う前に読んで直してください。</p>
    <div id="suggest" class="row">
      <button type="button" class="btn" data-kind="polite" aria-disabled="false">丁寧に承諾する</button>
      <button type="button" class="btn" data-kind="tue" aria-disabled="false">火曜を提案する</button>
      <button type="button" class="btn" data-kind="decline" aria-disabled="false">日程の再調整を頼む</button>
    </div>
    <div id="controls" class="row">
      <button type="button" id="stop" class="btn" aria-disabled="true">停止</button>
      <button type="button" id="adopt" class="btn" aria-disabled="true">この下書きを使う</button>
      <button type="button" id="resume" class="btn" aria-disabled="true">続きを書く</button>
      <button type="button" id="again" class="btn" aria-disabled="true">書き直す</button>
      <button type="button" id="undo-again" class="btn" aria-disabled="true">書き直しを取り消す</button>
    </div>
    <div id="status" class="status" role="status">提案を選ぶと、下書きを作ります。止めるには「停止」か Esc。</div>
    <label for="draft" class="lbl">下書き</label>
    <textarea id="draft" rows="8" readonly></textarea>
  </section>

  <section aria-labelledby="reply-title">
    <h2 id="reply-title">返信</h2>
    <textarea id="reply" rows="6" aria-label="返信の本文"></textarea>
    <div class="row">
      <button type="button" id="undo-adopt" class="btn" aria-disabled="true">採用を取り消す</button>
    </div>
    <div id="reply-status" class="status" role="status"></div>
  </section>
</main>
```

```css
:root {
  color-scheme: light dark;
  --bg: #f1eafb; --surface: #e8dff4; --text: #261a33; --text-2: #4e4259; --accent: #7b2fc4; --on-accent: #ffffff;
  --line: #766a84; --error: #b3261e; --flash: #ddccf7;
}
@media (prefers-color-scheme: dark) {
  :root { --bg: #1a1422; --surface: #241c2f; --text: #f3eef8; --text-2: #c0b5cc; --accent: #d69af8; --on-accent: #1a1422;
          --line: #9a8da8; --error: #ff8a80; --flash: #3b2a63; }
}
body { margin: 0; background: var(--bg); color: var(--text); line-height: 1.7;
  font-family: system-ui, -apple-system, "Hiragino Sans", "Yu Gothic UI", "Noto Sans CJK JP", sans-serif; }
.page { max-width: 640px; margin: 0 auto; padding: 24px 16px 64px; }
h1 { font-size: 24px; line-height: 32px; margin: 0 0 16px; }
h2 { font-size: 18px; line-height: 26px; margin: 24px 0 8px; }
:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
.mail { padding: 12px 16px; border: 1px solid var(--line); border-radius: 8px; background: var(--surface); }
.mail p { margin: 0; }
.meta { color: var(--text-2); font-size: 14px; }
.note { margin: 0 0 4px; color: var(--text-2); }
.row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin: 8px 0; }
.btn { min-height: 44px; padding: 0 14px; border: 1px solid var(--line); border-radius: 8px; background: var(--bg); color: var(--text); font: inherit; cursor: pointer; }
.btn-main { border-color: var(--accent); background: var(--accent); color: var(--on-accent); font-weight: 600; }
.btn[aria-disabled="true"] { opacity: 0.5; cursor: not-allowed; }       /* 押せない状態。disabled 属性は使わない（フォーカスが外れる）*/
.lbl { display: block; margin-top: 12px; font-size: 14px; color: var(--text-2); }
textarea { display: block; box-sizing: border-box; width: 100%; padding: 10px 12px; border: 1px solid var(--line); border-radius: 8px;
  background: var(--bg); color: var(--text); font: inherit; line-height: 1.7; resize: vertical; }
#draft[readonly] { background: var(--surface); }
.status { min-height: 3.4em; margin: 4px 0 0; }                   /* 2 行分を確保し、文言の長さで下の欄が動かない */
.error { color: var(--error); }
.flash { background: var(--flash); }

/* 生成中の点の脈動（1.2 秒周期・点滅ではなく緩やかな変化）。動きを減らす設定では止める */
@keyframes pulse { 0%, 100% { opacity: 0.3; } 50% { opacity: 1; } }
.dots { animation: pulse 1.2s ease-in-out infinite; }
@media (prefers-reduced-motion: reduce) { .dots { animation: none; } }
```

```js
/* 連打対策（スクリプトを持つ 4 例で共通）: 時間で押下を捨てず、キーの押しっぱなしと、同じ位置の 2 回目以降のクリックだけを無視する */
const actionable = (t) => t.closest && t.closest('button, a[href], label, input[type="checkbox"]');   // label（とその子）も対象。label の既定動作が作る checkbox の click（detail が 0）を、label の段階で止める
document.addEventListener('keydown', (e) => { if (e.repeat && (e.key === 'Enter' || e.key === ' ') && actionable(e.target)) e.preventDefault(); }, true);
document.addEventListener('click', (e) => { if (e.detail > 1 && actionable(e.target)) { e.preventDefault(); e.stopImmediatePropagation(); } }, true);
document.addEventListener('mousedown', (e) => { if (e.detail > 1 && actionable(e.target)) e.preventDefault(); }, true);   // 2 回目の押下で、フォーカスを動かさない（行が上がってきて、別の削除へ移るのを防ぐ）

const params = new URLSearchParams(location.hash.slice(1));
const clamp = (v, min, max, d) => {                                           // 未指定（null・空）は、必ず既定値 d にする
  if (v === null || v.trim() === '') return d;
  const n = Number(v); return Number.isFinite(n) ? Math.min(max, Math.max(min, n)) : d;
};
const TICK = clamp(params.get('tick'), 5, 500, 50), STEP = 2, THINK = clamp(params.get('think'), 0, 3000, 700);   // 本 skill の目安
const FAIL = params.get('fail') === '1';                                      // 擬似の失敗（途中で 1 回）
const DRAFTS = {
  polite: '山本様\n\nお世話になっております。来週の打ち合わせの件、ご連絡ありがとうございます。火曜、木曜のどちらでも参加できます。ご都合のよい日をお知らせください。\n\nどうぞよろしくお願いいたします。',
  tue: '山本様\n\nお世話になっております。来週の打ち合わせは、火曜日の午後はいかがでしょうか。もし難しければ、木曜日の午前でも調整できます。ご確認をお願いいたします。\n\nどうぞよろしくお願いいたします。',
  decline: '山本様\n\nお世話になっております。申し訳ありませんが、来週は火曜も木曜も予定が埋まっております。再来週の日程で、改めて候補をいただけないでしょうか。\n\nどうぞよろしくお願いいたします。',
};
const $ = (id) => document.getElementById(id);
const reduce = matchMedia('(prefers-reduced-motion: reduce)');
const enable = (b, on) => b.setAttribute('aria-disabled', String(!on));       // 隠さず、位置を保つ
const onClick = (b, fn) => b.addEventListener('click', () => { if (b.getAttribute('aria-disabled') !== 'true') fn(); });
// pos: 擬似の応答のうち、ここまで出した文字数。base: この回の前から欄にあった文（直した分を含む）。startPos: この回を始めた位置
let kind = null, pos = 0, base = '', startPos = 0, timer = 0, state = 'idle', failedOnce = false, prevReply = null;
let saved = null;                                                            // 書き直しの前の版（1 段だけ）。{ value, kind, pos, state }。kind は、その版を作った提案の種類（自分で入力しただけなら null）

function say(id, text, { busy = false, error = false } = {}) {               // 状態だけを通知（S100）
  const s = $(id); s.textContent = text; s.className = 'status' + (error ? ' error' : '');
  if (busy) { const d = document.createElement('span'); d.className = 'dots'; d.setAttribute('aria-hidden', 'true'); d.textContent = '…'; s.append(d); }
}
const sayAi = (t, o) => say('status', t, o), sayReply = (t, o) => say('reply-status', t, o);
function setState(next) {                                                    // 状態の表のとおりに、ボタンを押せる・押せないにする
  state = next;
  const busy = next === 'thinking' || next === 'writing', has = $('draft').value.trim() !== '';
  $('suggest').querySelectorAll('button').forEach((b) => enable(b, !busy));
  enable($('stop'), busy); enable($('adopt'), !busy && has); enable($('again'), !busy && has && ready());
  enable($('resume'), next === 'stopped' || next === 'error'); enable($('undo-again'), !busy && saved !== null);
  $('draft').readOnly = busy; $('draft').setAttribute('aria-busy', String(busy));
  $('adopt').classList.toggle('btn-main', next === 'done');                  // 次の一手を 1 つだけ強調する
  $('resume').classList.toggle('btn-main', next === 'stopped' || next === 'error');
}
const ready = () => Object.hasOwn(DRAFTS, kind);                             // 下書きを作った提案の種類があるか（自分で入力しただけの下書きは、無い）
function start(k, resume) {
  if (!Object.hasOwn(DRAFTS, k)) return;                                    // 種類が無効なら、何もしない（下書きも消さない）
  clearInterval(timer); clearTimeout(timer);
  if (!resume) {
    if ($('draft').value.trim() !== '') saved = { value: $('draft').value, kind, pos, state };   // 置き換える前の版（直した文を含む）を 1 段だけ残す。空なら、既にある保持を上書きしない
    pos = 0; base = ''; $('draft').value = '';
  }
  else base = $('draft').value;                                              // 直した分を残し、その後ろへ続きを足す
  startPos = pos; kind = k; setState('thinking');
  sayAi('返信の要点を整理しています', { busy: true });
  timer = setTimeout(write, resume ? 0 : THINK);
}
function write() {
  setState('writing'); sayAi('下書きを書いています', { busy: true });
  const text = DRAFTS[kind];
  if (reduce.matches) { pos = text.length; $('draft').value = base + text.slice(startPos); return finish(); }   // 動きを減らす設定では、書き終えてから全文を出す
  timer = setInterval(() => {
    pos = Math.min(text.length, pos + STEP); $('draft').value = base + text.slice(startPos, pos);
    if (FAIL && !failedOnce && pos >= text.length / 2) {
      failedOnce = true; clearInterval(timer); setState('error'); sayAi('下書きを最後まで作れませんでした。ここまでの下書きは残してあります。', { error: true });
    } else if (pos >= text.length) { clearInterval(timer); finish(); }
  }, TICK);
}
function finish() { setState('done'); sayAi('下書きができました。直して使えます。'); }
function stop() {
  if (state !== 'thinking' && state !== 'writing') return;
  clearInterval(timer); clearTimeout(timer); setState('stopped');
  sayAi('停止しました。ここまでの下書きは残してあります。');
}
document.querySelectorAll('#suggest [data-kind]').forEach((b) => onClick(b, () => start(b.dataset.kind, false)));
onClick($('stop'), stop);
addEventListener('keydown', (e) => {                                          // 返信などを入力しているときの Esc は、生成を止めない
  if (e.key === 'Escape' && !document.activeElement.matches('textarea:not([readonly])')) stop();
});
onClick($('resume'), () => start(kind, true));
onClick($('again'), () => start(kind, false));
$('draft').addEventListener('input', () => {
  const has = $('draft').value.trim() !== '';
  enable($('adopt'), has); enable($('again'), has && ready());
  saved = null; enable($('undo-again'), false);                              // 新しい下書きを直したら、直した分を失わないよう、取り消しは押せなくする
});
onClick($('undo-again'), () => {                                             // 1 つ前の版と、その時の状態へ戻す
  if (!saved) return;
  const prev = saved; saved = null;
  $('draft').value = prev.value; kind = prev.kind; pos = prev.pos; setState(prev.state);
  sayAi('書き直しを取り消しました。1 つ前の下書きに戻しました。');
});

function flash() { $('reply').classList.add('flash'); setTimeout(() => $('reply').classList.remove('flash'), 1200); }
onClick($('adopt'), () => {                                                  // 置き換えは取り消せる（S71・S72）
  if ($('undo-adopt').getAttribute('aria-disabled') === 'true') prevReply = $('reply').value;   // 採用済みなら、元の返信を上書きしない
  $('reply').value = $('draft').value; enable($('undo-adopt'), true);
  flash(); sayReply('下書きを返信に入れました。');
});
onClick($('undo-adopt'), () => {
  $('reply').value = prevReply; enable($('undo-adopt'), false);
  flash(); sayReply('採用を取り消しました。返信を元の本文に戻しました。');
});
$('reply').addEventListener('input', () => enable($('undo-adopt'), false));   // 返信を直したら、採用の取り消しは押せなくする（直した分を失わないため）
setState('idle');
```

試作のため、スクリプトはインラインで書いてよい。本番では外部ファイルにするか、CSP の nonce を付ける。
