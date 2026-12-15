# 例: 番号から決まる線と円で、ポスターと Web 版を作る（朗読会の告知）: コード断片

[generative-poster.md](../generative-poster.md) の「コード断片」の節を分けた。

外部のライブラリ・スクリプト・フォント・計測は使わない。`compose(seed)` が構成を返し、`toSvg` が画面の SVG と書き出しの SVG を作り、網点は同じ構成を WebGL（WebGL 1）の 1 枚のシェーダーで描く。SVG の文字列には、数値の書式化と、検査した固定の色だけを入れる。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>夜の図書館 朗読会</title>
<style>
  :root { color-scheme: light dark; --paper: #f2eee4; --ink: #1c2b4a; --fg: #1c2b4a; }
  @media (prefers-color-scheme: dark) { :root { --paper: #141821; --ink: #e6dcc3; --fg: #e6dcc3; } }
  * { box-sizing: border-box; }
  body { margin: 0; background: var(--paper); color: var(--fg); font: 16px/1.7 system-ui, sans-serif; }
  .page { display: grid; gap: 1.5rem; align-items: start; max-width: 60rem; margin: 0 auto; padding: clamp(1rem, 4vw, 3rem); }
  @media (min-width: 48rem) { .page { grid-template-columns: 24rem 1fr; } }
  #poster { position: relative; width: 100%; max-width: 24rem; aspect-ratio: 3 / 4; margin: 0; color: var(--ink);
            border: 1px solid currentColor; }
  #poster svg, #poster canvas { position: absolute; inset: 0; width: 100%; height: 100%; display: block; }
  #poster canvas { display: none; }
  #poster.gl canvas { display: block; }
  #poster.gl svg { display: none; }
  h1 { margin: 0 0 0.5rem; font-size: clamp(1.75rem, 6vw, 2.5rem); line-height: 1.25; overflow-wrap: anywhere; }
  p { margin: 0 0 1rem; }
  .row { display: flex; flex-wrap: wrap; gap: 0.75rem; align-items: center; }
  button, input, a.btn { font: inherit; color: inherit; background: transparent; border: 1px solid currentColor; border-radius: 0.25rem; padding: 0.5rem 0.875rem; }
  input { width: 6rem; }
  a.btn { text-decoration: none; display: inline-block; }
  [hidden] { display: none !important; }
  #halftone .state { display: inline-block; margin-left: 0.625rem; padding-left: 0.625rem; border-left: 1px solid currentColor; }   /* 状態の文字。塗りの有無では示さない */
  #halftone .state::before { content: "網点\A通常"; display: block; height: 0; overflow: hidden; visibility: hidden; white-space: pre; }   /* 幅を長い方に固定する（押しても動かない）。基準線は実際の文字の行 */
</style>
</head>
<body>
<main class="page">
  <figure id="poster"><!-- 層 1: JS が SVG を描く。既定の表示であり、書き出しの原本でもある --><canvas aria-hidden="true"></canvas></figure>
  <div>
    <h1>夜の図書館 朗読会</h1>
    <p>5 月 10 日（土）19:00 開演。会場は港町ホール 2 階。入場無料、先着 40 名。</p>
    <p>図は、番号から決まる線と円の構成。同じ番号なら、いつでも同じ形になる。</p>
    <div class="row">
      <label>構図の番号 <input id="seed" type="number" min="0" max="9999" step="1" value="7"></label>
      <button type="button" id="next">別の構図</button>
      <button type="button" id="halftone" aria-pressed="false" hidden>網点の質感で見る<span class="state" aria-hidden="true">通常</span></button>
      <a class="btn" id="save" download="poster.svg" href="#">この構図を SVG で保存</a>
    </div>
  </div>
</main>
<script>
(() => {
  const W = 300, H = 400, NC = 10, NL = 6;     // 図の座標系（3:4）と、円・線の数
  const poster = document.getElementById('poster');
  const canvas = poster.querySelector('canvas');
  const seedEl = document.getElementById('seed');
  const btnHalf = document.getElementById('halftone');
  const halfState = btnHalf.querySelector('.state');
  const link = document.getElementById('save');
  const MAX_DPR = 2;                           // 描画 DPR の上限（本 skill の目安。出典なし）

  // 番号 → 構成。番号は一度混ぜてから、線形合同法の初期値にする（隣の番号で先頭の円が一定量ずつ動くのを避ける）。同じ番号なら同じ構成になる。
  // 混ぜる定数（0x9e3779b9・0x85ebca6b・0xc2b2ae35）と、線形合同法の定数（1664525・1013904223）は、広く知られた既存の値で、由来と利用条件は未確認（出典なし）
  function compose(seed) {
    let h = seed + 0x9e3779b9;
    h = Math.imul(h ^ (h >>> 16), 0x85ebca6b); h = Math.imul(h ^ (h >>> 13), 0xc2b2ae35); h ^= h >>> 16;
    let s = (h >>> 0) || 1;
    const rnd = () => (s = (Math.imul(s, 1664525) + 1013904223) >>> 0) / 4294967296;
    const circles = [], lines = [];
    for (let i = 0; i < NC; i++) circles.push({ x: 30 + rnd() * 240, y: 40 + rnd() * 320, r: 12 + rnd() * 58, tone: 0.25 * (1 + Math.floor(rnd() * 4)) });
    for (let i = 0; i < NL; i++) {
      const a = Math.floor(rnd() * 4) * Math.PI / 4, len = 80 + rnd() * 140, x = rnd() * W, y = rnd() * H;
      lines.push({ x1: x, y1: y, x2: x + len * Math.cos(a), y2: y + len * Math.sin(a) });
    }
    return { circles, lines };
  }
  const f = (v) => v.toFixed(1);
  const COLOR = /^(#[0-9a-f]{6}|currentColor|none)$/;    // 色は固定の書式だけを通す。利用者の入力は入れない
  function toSvg(c, ink, paper, size) {        // 文字列に入るのは、数値の書式化と、検査済みの色だけ
    if (!COLOR.test(ink) || !COLOR.test(paper)) throw new Error('color');
    const body = c.circles.map((o) => `<circle cx="${f(o.x)}" cy="${f(o.y)}" r="${f(o.r)}" fill="${ink}" fill-opacity="${o.tone}"/>`).join('')
      + c.lines.map((l) => `<line x1="${f(l.x1)}" y1="${f(l.y1)}" x2="${f(l.x2)}" y2="${f(l.y2)}" stroke="${ink}" stroke-width="1.2"/>`).join('');
    const dim = size ? ` width="${size[0]}" height="${size[1]}"` : '';     // 単体で開いたときの表示の大きさ
    return `<svg xmlns="http://www.w3.org/2000/svg"${dim} viewBox="0 0 ${W} ${H}"><rect width="${W}" height="${H}" fill="${paper}"/>${body}</svg>`;
  }

  let comp, gl = null, loc = {}, showGL = false, lost = false;

  function show(seed) {
    comp = compose(seed);
    poster.querySelector('svg')?.remove();
    poster.insertAdjacentHTML('afterbegin', toSvg(comp, 'currentColor', 'none').replace('<svg ', '<svg aria-hidden="true" '));
    // 印刷・書き出し用は、画面の配色に依らず紙色と墨色を固定する
    if (link.dataset.blob) URL.revokeObjectURL(link.dataset.blob);          // 前の URL を解放する
    link.href = link.dataset.blob = URL.createObjectURL(new Blob([toSvg(comp, '#1c2b4a', '#f2eee4', ['300mm', '400mm'])], { type: 'image/svg+xml' }));
    if (showGL) drawGL();
  }

  // --- 任意の拡張: 網点の質感（WebGL）。1 回描くだけで、アニメーションは無い ---
  const VERT = 'attribute vec2 aPos; void main(){ gl_Position = vec4(aPos, 0.0, 1.0); }';
  // 図の単位を H（400）で割った値（高さが 1、幅が 0.75）でシェーダーに渡す。距離の二乗・dot の最大は約 0.3、網目の座標の最大は 100 で、
  // mediump の保証範囲（±2^14）に収まる。精度の分岐（highp の有無）があっても、同じ見た目になる
  const frag = (prec) => `
precision ${prec} float;
uniform vec2 uRes; uniform vec3 uC[${NC}]; uniform float uTone[${NC}]; uniform vec4 uL[${NL}]; uniform vec3 uInk;
float density(vec2 p) {                        // p は正規化した図の座標（x は 0〜0.75、y は 0〜1）
  float d = 0.0;
  for (int i = 0; i < ${NC}; i++) if (length(p - uC[i].xy) < uC[i].z) d = max(d, uTone[i]);
  return d;
}
void main() {
  vec2 p = vec2(gl_FragCoord.x, uRes.y - gl_FragCoord.y) * (${W}.0 / ${H}.0 / uRes.x);   // 図の単位 ÷ ${H}。横幅（0.75）を基準に、SVG と同じ縮尺にする
  const float CELL = 5.0 / ${H}.0;               // 網目の 1 つの大きさ（図の単位で 5）
  mat2 R = mat2(0.7071, -0.7071, 0.7071, 0.7071);   // 45 度の網目
  vec2 q = R * p / CELL, cell = floor(q) + 0.5;
  float dens = density(CELL * (cell * R));          // 網目の中心での濃さ（R の逆は転置）
  float dist = length(fract(q) - 0.5);
  float rad = sqrt(dens) * 0.7071;
  float ink = (1.0 - smoothstep(rad - 0.06, rad + 0.06, dist)) * step(0.01, dens);
  float line = 0.0;
  for (int i = 0; i < ${NL}; i++) {
    vec2 a = uL[i].xy, ba = uL[i].zw - a, pa = p - a;
    float h = clamp(dot(pa, ba) / dot(ba, ba), 0.0, 1.0);
    line = max(line, 1.0 - smoothstep(0.4, 1.4, length(pa - ba * h) * ${H}.0));   // 線の太さは図の単位で比べる
  }
  float a = max(ink, line);
  gl_FragColor = vec4(uInk * a, a);
}`;
  function compile(type, src) {
    const sh = gl.createShader(type); gl.shaderSource(sh, src); gl.compileShader(sh);
    if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(sh));
    return sh;
  }
  function build() {
    const prog = gl.createProgram();
    gl.attachShader(prog, compile(gl.VERTEX_SHADER, VERT));
    const hp = gl.getShaderPrecisionFormat(gl.FRAGMENT_SHADER, gl.HIGH_FLOAT);   // highp が使えるか（precision が 0 なら使えない）
    gl.attachShader(prog, compile(gl.FRAGMENT_SHADER, frag(hp && hp.precision > 0 ? 'highp' : 'mediump')));
    gl.linkProgram(prog);
    if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(prog));
    gl.useProgram(prog);
    gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 1, -1, -1, 1, 1, 1]), gl.STATIC_DRAW);
    const l = gl.getAttribLocation(prog, 'aPos'); gl.enableVertexAttribArray(l); gl.vertexAttribPointer(l, 2, gl.FLOAT, false, 0, 0);
    for (const u of ['uRes', 'uC', 'uTone', 'uL', 'uInk']) loc[u] = gl.getUniformLocation(prog, u);
  }
  function drawGL() {
    const dpr = Math.min(window.devicePixelRatio || 1, MAX_DPR);
    canvas.width = Math.max(1, Math.round(canvas.clientWidth * dpr));
    canvas.height = Math.max(1, Math.round(canvas.clientHeight * dpr));
    gl.viewport(0, 0, canvas.width, canvas.height);
    const m = getComputedStyle(poster).color.match(/[\d.]+/g).map(Number);
    gl.clearColor(0, 0, 0, 0); gl.clear(gl.COLOR_BUFFER_BIT);
    gl.uniform2f(loc.uRes, canvas.width, canvas.height);
    gl.uniform3fv(loc.uC, comp.circles.flatMap((o) => [o.x / H, o.y / H, o.r / H]));
    gl.uniform1fv(loc.uTone, comp.circles.map((o) => o.tone));
    gl.uniform4fv(loc.uL, comp.lines.flatMap((o) => [o.x1 / H, o.y1 / H, o.x2 / H, o.y2 / H]));
    gl.uniform3f(loc.uInk, m[0] / 255, m[1] / 255, m[2] / 255);
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
  }
  function setGL(on) {
    showGL = on && !!gl && !lost;
    poster.classList.toggle('gl', showGL);       // canvas を表示してから大きさを測る
    btnHalf.setAttribute('aria-pressed', String(showGL));   // ラベルは固定。支援技術へは aria-pressed で示す
    halfState.textContent = showGL ? '網点' : '通常';        // 目には、同じ値から作った文字で示す（クリックでも文脈の喪失でも、ここを通るのでずれない）
    if (showGL) drawGL();
  }

  gl = canvas.getContext('webgl', { antialias: false, depth: false, powerPreference: 'low-power' });
  if (gl) { try { build(); btnHalf.hidden = false; } catch (e) { gl = null; } }
  btnHalf.addEventListener('click', () => setGL(!showGL));
  canvas.addEventListener('webglcontextlost', (e) => { e.preventDefault(); lost = true; setGL(false); btnHalf.hidden = true; });
  canvas.addEventListener('webglcontextrestored', () => { try { build(); lost = false; btnHalf.hidden = false; } catch (e) { gl = null; } });
  window.addEventListener('resize', () => showGL && drawGL());
  matchMedia('(prefers-color-scheme: dark)').addEventListener('change', () => showGL && drawGL());

  const read = () => { const v = seedEl.valueAsNumber; return Number.isInteger(v) && v >= 0 && v <= 9999 ? v : 7; };   // 空欄・不正値は NaN
  seedEl.addEventListener('change', () => { seedEl.value = String(read()); show(read()); });   // 欄の表示も戻す
  document.getElementById('next').addEventListener('click', () => { seedEl.value = String((read() + 1) % 10000); show(read()); });
  show(read());
})();
</script>
</body>
</html>
```

仕様との突き合わせ: 番号の入力は `valueAsNumber` で読み、`Number.isInteger` と範囲で検査し、外れたら 7 に戻して欄の表示も戻す。`insertAdjacentHTML` は 1 か所で、入る文字列は `toSvg` が組み立てたものだけである。canvas は、`gl` のクラスを付けて表示してから大きさを測る。シェーダーの円の数 10・線の数 6 は、JS の定数 `NC`・`NL` から文字列に差し込み、2 か所の食い違いを防ぐ。

### ライブラリを使う場合

本例は、ライブラリを使わないほうが小さく済む。2D の構成と SVG の書き出しが中心で、3D のシーンもカメラも要らない。

- three.js（three@0.187.0。S147）を使っても、全面の板に網点のシェーダーを掛ける作りになり、`../shader-gradient-background/code.md` の小節と同じになる。利点は小さい。版と完全性の扱い（S43、S49）は、その小節のとおり
- 生成芸術の入口の道具には p5.js がある。公式は、コードで絵を作り、学ぶための親しみやすい道具と説明する（S15）。英語の原文（S15）: "p5.js is a friendly tool for learning to code and make art." 日本語は要旨。使うなら、`p5@2.4.0`（2026-11-16 に npm の latest として確認した版。出典なし）のように完全な版番号で固定する。`@latest`・範囲指定・版の省略・タグ名は使わない。完全性は、セルフホストか Subresource Integrity で確かめる（p5.js の配布ファイルとそのハッシュは、本例で確認していない。未実行）。CSP・nonce の扱いは `../shader-gradient-background/code.md` の同名の小節のとおり
- どちらを使っても、構成を作る `compose` を、描画から切り離しておく。書き出しの SVG と、画面の描画が、同じ元から出るため

未実行（本節に、実行するコードは載せない）。
