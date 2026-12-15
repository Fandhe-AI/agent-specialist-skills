# 例: 3D モデルが無いまま、粒子で製品の輪郭を描く（卓上ランプのファーストビュー）: コード断片

[particle-product-hero.md](../particle-product-hero.md) の「コード断片」の節を分けた。

外部のライブラリ・スクリプト・フォント・計測は使わない。素の WebGL（WebGL 1）で、位置は式から作り、頂点シェーダーで「散らばった位置」と「輪の位置」を混ぜる。行列は自前で計算する。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Halo 卓上の輪のランプ</title>
<style>
  :root { color-scheme: light dark; --bg: #f5f1ea; --fg: #1f1a14; --dot: #7a4a1c; }
  @media (prefers-color-scheme: dark) { :root { --bg: #12100e; --fg: #f2ece2; --dot: #f2b866; } }
  * { box-sizing: border-box; }
  body { margin: 0; background: var(--bg); color: var(--fg); font: 16px/1.7 system-ui, sans-serif; }
  .hero { display: grid; grid-template-columns: 1fr; gap: 1.5rem; align-items: center;
          max-width: 72rem; margin: 0 auto; padding: clamp(1rem, 4vw, 3rem); }
  @media (min-width: 48rem) { .hero { grid-template-columns: 1fr 1fr; min-height: 80vh; } }
  .stage { position: relative; width: 100%; max-width: 32rem; aspect-ratio: 1; justify-self: center; color: var(--dot); }
  .stage canvas, .stage svg { position: absolute; inset: 0; width: 100%; height: 100%; }
  .stage canvas { display: none; }
  .stage.gl canvas { display: block; }
  .stage.gl svg { display: none; }              /* 層 1（SVG）は WebGL が動いている間だけ隠す */
  h1 { margin: 0 0 0.5rem; font-size: clamp(1.75rem, 6vw, 3rem); line-height: 1.2; overflow-wrap: anywhere; }
  p { margin: 0 0 1rem; max-width: 32em; }
  .row { display: flex; flex-wrap: wrap; gap: 0.75rem; }
  button { font: inherit; padding: 0.625rem 1rem; color: var(--fg); background: transparent;
           border: 1px solid currentColor; border-radius: 0.25rem; }
  button[hidden] { display: none; }
  #pause .state { display: inline-block; margin-left: 0.625rem; padding-left: 0.625rem; border-left: 1px solid currentColor; }   /* 状態の文字。塗りの有無では示さない */
  #pause .state::before { content: "回転している\A止めている"; display: block; height: 0; overflow: hidden; visibility: hidden; white-space: pre; }   /* 幅を長い方に固定する（押しても動かない）。基準線は実際の文字の行 */
</style>
</head>
<body>
<main class="hero">
  <div>
    <h1>Halo 卓上の輪のランプ</h1>
    <p>直径 18 cm の輪が、机の上で静かに光る。明るさは 3 段階、電源は USB-C。</p>
    <div class="row">
      <button type="button" id="replay">もう一度組み上げる</button>
      <button type="button" id="pause" aria-pressed="true">回転させる<span class="state" aria-hidden="true">回転している</span></button>
    </div>
  </div>
  <div class="stage" id="stage">
    <canvas aria-hidden="true"></canvas>
    <!-- 層 1: 点線の輪（静止）。JS が無い・WebGL が使えないときの既定 -->
    <svg viewBox="0 0 200 200" aria-hidden="true" fill="none" stroke="currentColor" stroke-linecap="round">
      <g transform="translate(100 100) rotate(-18)">
        <ellipse rx="78" ry="34" stroke-width="5" stroke-dasharray="0.1 6.5"/>
        <ellipse rx="70" ry="28" stroke-width="3.5" stroke-dasharray="0.1 5.5" opacity="0.7"/>
        <ellipse rx="86" ry="40" stroke-width="2.5" stroke-dasharray="0.1 5" opacity="0.5"/>
      </g>
    </svg>
  </div>
</main>
<script>
(() => {
  const stage = document.getElementById('stage');
  const canvas = stage.querySelector('canvas');
  const replay = document.getElementById('replay');
  const pause = document.getElementById('pause');
  const pauseState = pause.querySelector('.state');
  const reduce = matchMedia('(prefers-reduced-motion: reduce)');
  const dark = matchMedia('(prefers-color-scheme: dark)');
  const small = matchMedia('(max-width: 640px), (pointer: coarse)');
  // 性能予算（すべて本 skill の目安。出典なし。測って決める）
  const SMALL = small.matches;                 // 読み込み時に 1 回だけ読む（途中で変わっても粒子数は変えない）
  const N = SMALL ? 4000 : 24000;              // 粒子数
  const MAX_DPR = 2;                           // 描画 DPR の上限
  const BUILD_SEC = 2.6;                       // 組み上がるまでの時間

  const VERT = `
attribute vec3 aStart; attribute vec3 aTarget; attribute float aSeed;
uniform mat4 uMvp; uniform float uProgress, uSize;
varying mediump float vA;                     // 頂点とフラグメントで同じ精度を明示する（0〜1 の値）
void main() {
  float k = clamp(uProgress * 1.4 - aSeed * 0.4, 0.0, 1.0);   // 粒子ごとに到着を遅らせる
  k = k * k * (3.0 - 2.0 * k);
  vec4 pos = uMvp * vec4(mix(aStart, aTarget, k), 1.0);
  gl_Position = pos;
  gl_PointSize = max(1.0, uSize / pos.w);
  vA = 0.35 + 0.65 * k;
}`;
  const FRAG = `
precision mediump float;
uniform vec3 uColor; varying mediump float vA;
void main() {
  float d = length(gl_PointCoord - 0.5);
  float a = (1.0 - smoothstep(0.15, 0.5, d)) * vA;               // 中心から外へ弱くする（edge0 < edge1 の順で書く）
  gl_FragColor = vec4(uColor * a, a);                          // 乗算済みアルファ
}`;

  // 乱数は線形合同法（seed 固定。同じ見た目を再現できる）。定数は広く知られた既存の値で、由来は未確認（出典なし）
  let s = 12345;
  const rnd = () => (s = (Math.imul(s, 1664525) + 1013904223) >>> 0) / 4294967296;
  const start = new Float32Array(N * 3), target = new Float32Array(N * 3), seed = new Float32Array(N);
  for (let i = 0; i < N; i++) {
    const u = rnd() * Math.PI * 2, v = rnd() * Math.PI * 2, R = 1, r = 0.26;   // 輪（トーラス）の式
    target.set([(R + r * Math.cos(v)) * Math.cos(u), r * Math.sin(v), (R + r * Math.cos(v)) * Math.sin(u)], i * 3);
    start.set([(rnd() - 0.5) * 5, (rnd() - 0.5) * 5, (rnd() - 0.5) * 5], i * 3);
    seed[i] = rnd();
  }

  function mvp(angle, aspect) {                // 列優先。透視 × 平行移動 × X 回転 × Y 回転
    const f = 1 / Math.tan(0.4), n = 0.1, fa = 20, cy = Math.cos(angle), sy = Math.sin(angle), t = 0.9, ct = Math.cos(t), st = Math.sin(t);
    const R = [cy, st * sy, -ct * sy, 0,   0, ct, st, 0,   sy, -st * cy, ct * cy, 0,   0, 0, -3.6, 1];
    const P = [f / aspect, 0, 0, 0,   0, f, 0, 0,   0, 0, (fa + n) / (n - fa), -1,   0, 0, 2 * fa * n / (n - fa), 0];
    const o = new Float32Array(16);
    for (let c = 0; c < 4; c++) for (let r = 0; r < 4; r++) { let a = 0; for (let k = 0; k < 4; k++) a += P[k * 4 + r] * R[c * 4 + k]; o[c * 4 + r] = a; }
    return o;
  }

  let gl = null, prog, loc = {}, raf = 0, last = 0;
  let progress = 0, angle = 0.6, userPaused = false, inView = true, pageVisible = !document.hidden, lost = false;

  function compile(type, src) {
    const sh = gl.createShader(type); gl.shaderSource(sh, src); gl.compileShader(sh);
    if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(sh));
    return sh;
  }
  function build() {
    prog = gl.createProgram();
    gl.attachShader(prog, compile(gl.VERTEX_SHADER, VERT));
    gl.attachShader(prog, compile(gl.FRAGMENT_SHADER, FRAG));
    gl.linkProgram(prog);
    if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(prog));
    gl.useProgram(prog);
    for (const [name, data, size] of [['aStart', start, 3], ['aTarget', target, 3], ['aSeed', seed, 1]]) {
      const b = gl.createBuffer();
      gl.bindBuffer(gl.ARRAY_BUFFER, b); gl.bufferData(gl.ARRAY_BUFFER, data, gl.STATIC_DRAW);
      const l = gl.getAttribLocation(prog, name); gl.enableVertexAttribArray(l); gl.vertexAttribPointer(l, size, gl.FLOAT, false, 0, 0);
    }
    for (const u of ['uMvp', 'uProgress', 'uSize', 'uColor']) loc[u] = gl.getUniformLocation(prog, u);
    gl.enable(gl.BLEND);
    resize();
  }
  function resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, MAX_DPR);
    canvas.width = Math.max(1, Math.round(canvas.clientWidth * dpr));
    canvas.height = Math.max(1, Math.round(canvas.clientHeight * dpr));
    gl.viewport(0, 0, canvas.width, canvas.height);
    draw();
  }
  function draw() {
    gl.clearColor(0, 0, 0, 0); gl.clear(gl.COLOR_BUFFER_BIT);
    if (dark.matches) { gl.blendFunc(gl.ONE, gl.ONE); gl.uniform3f(loc.uColor, 0.95, 0.72, 0.4); }              // 暗い地: 加算で光らせる
    else { gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA); gl.uniform3f(loc.uColor, 0.48, 0.29, 0.11); }          // 明るい地: 通常の重ね
    gl.uniformMatrix4fv(loc.uMvp, false, mvp(angle, canvas.width / canvas.height));
    gl.uniform1f(loc.uProgress, progress);
    gl.uniform1f(loc.uSize, canvas.height * (SMALL ? 0.032 : 0.018));   // 距離 3.6 で約 0.5% 高さ
    gl.drawArrays(gl.POINTS, 0, N);
  }
  function loop(now) {
    const dt = Math.max(0, Math.min((now - last) / 1000, 0.1)); last = now;   // 負の値（古い時刻）と長い空白は進めない
    progress = Math.min(1, progress + dt / BUILD_SEC);
    if (!userPaused) angle += dt * 0.15;       // トグルが止めるのは回転だけ。組み上がりは最後まで進める
    draw();
    raf = userPaused && progress >= 1 ? 0 : requestAnimationFrame(loop);   // 組み上がって、回転も止めているなら、ループを止める
  }
  function update() {
    const run = gl && !lost && !reduce.matches && (!userPaused || progress < 1) && inView && pageVisible;
    if (run && !raf) { last = performance.now(); raf = requestAnimationFrame(loop); }
    if (!run && raf) { cancelAnimationFrame(raf); raf = 0; }
    if (gl && !lost && reduce.matches) { progress = 1; angle = 0.6; draw(); }   // 置き換え: 組み上がった形で静止
    replay.hidden = pause.hidden = !gl || lost || reduce.matches;
  }

  gl = canvas.getContext('webgl', { antialias: false, depth: false, powerPreference: 'low-power' });
  if (gl) {
    stage.classList.add('gl');                  // canvas を表示してから大きさを測る
    try { build(); } catch (e) { gl = null; stage.classList.remove('gl'); }
  }
  if (!gl) { replay.hidden = pause.hidden = true; return; }

  new ResizeObserver(resize).observe(canvas);
  new IntersectionObserver((entries) => { inView = entries[entries.length - 1].isIntersecting; update(); }).observe(stage);   // 記録は最後を採る
  document.addEventListener('visibilitychange', () => { pageVisible = !document.hidden; update(); });
  reduce.addEventListener('change', update);
  dark.addEventListener('change', () => gl && draw());
  replay.addEventListener('click', () => { progress = 0; update(); });   // 回転のトグルの状態は変えない
  pause.addEventListener('click', () => {
    userPaused = !userPaused;
    pause.setAttribute('aria-pressed', String(!userPaused));   // ラベルは固定。支援技術へは aria-pressed で示す
    pauseState.textContent = userPaused ? '止めている' : '回転している';   // 目には、同じ値から作った文字で示す（ずれない）
    update();
  });
  canvas.addEventListener('webglcontextlost', (e) => { e.preventDefault(); lost = true; update(); stage.classList.remove('gl'); });
  canvas.addEventListener('webglcontextrestored', () => {
    try { stage.classList.add('gl'); build(); lost = false; update(); } catch (e) { stage.classList.remove('gl'); }   // 失敗したら層 1 のまま
  });
  update();
})();
</script>
</body>
</html>
```

仕様との突き合わせ: 粒子数は `N`（4,000 または 24,000）で、描画は `drawArrays(gl.POINTS, 0, N)` の 1 回。描画の解像度は「clientWidth × min(DPR, 2)」。canvas を表示してから大きさを測るため、`gl` のクラスを先に付けている（付ける前は `display: none` で、大きさが 0 になる）。

### ライブラリを使う場合

three.js の `Points` と `ShaderMaterial` で同じ見た目を作れる。行列・カメラ・描画ループの枠組みを任せられる一方、版の固定と配布の扱いが増える。

- 版は three@0.187.0（r187。S147。S148 は区分 R）に固定する。`@latest`・範囲指定・版の省略・タグ名は使わない。import map で版を明示し（S43）、完全性は `integrity` で確かめる（S49）。外部ホストの乗っ取りの危険は S48、実例は S50（three.js の CDN の事例ではない）。対応しないブラウザでは検証されないことがあるので、セルフホストを第一にする。版を変えたらハッシュも計算し直し、合わなくても `integrity` を外さない。詳細は `../shader-gradient-background/code.md` の同名の小節にある
- r187 の `three.module.js` は `./three.core.js` を読み込む（2026-11-16 に取得したファイルで確認。出典なし）。`integrity` には 2 つの URL を載せる。ハッシュの値・計算と、別の経路（`npm pack` の tarball）での照合は、同じ小節にある。値は `../shader-gradient-background/code.md` の同名の小節にある。セルフホストなら、同じファイルを自分のサーバーから配る
- 手書きの GLSL は `WebGLRenderer` で使う。`WebGLRenderer` は純粋な WebGL 2 の用途で推奨され（S41）、`WebGPURenderer` は `ShaderMaterial` に対応しない（S40）。`WebGPURenderer` は実験段階との記述もある（S39）
- WebGL 2 を使えない端末やブラウザが、今もありうると three.js のマニュアルは述べる（S62）。使えないとき層 1 を見せる点は本体と同じ
- 使い終えた資源は自分で解放する（`geometry.dispose()`・`material.dispose()`・`renderer.dispose()`。S60、S55）

未実行（本節のコードは描画を確かめていない）:

```html
<script type="module">
import * as THREE from 'three';                     // import map と integrity は上の注意のとおり
// N・target・start・seed は、本体の for ループと同じ式で作ったものを使う（この節では再掲しない）。FRAG は本体の GLSL の文字列定数を、この module に写す
const N = matchMedia('(max-width: 640px), (pointer: coarse)').matches ? 4000 : 24000;
const dark = matchMedia('(prefers-color-scheme: dark)').matches;
const geometry = new THREE.BufferGeometry();
geometry.setAttribute('position', new THREE.BufferAttribute(target, 3));   // 輪の位置（本体の式で作る）
geometry.setAttribute('aStart', new THREE.BufferAttribute(start, 3));
geometry.setAttribute('aSeed', new THREE.BufferAttribute(seed, 1));
const material = new THREE.ShaderMaterial({
  uniforms: { uProgress: { value: 0 }, uSize: { value: 40 }, uColor: { value: dark ? new THREE.Vector3(0.95, 0.72, 0.4) : new THREE.Vector3(0.48, 0.29, 0.11) } },   // THREE.Color は色空間の変換が入るので、本体と同じ値を Vector3 で渡す
  vertexShader: `
    attribute vec3 aStart; attribute float aSeed; uniform float uProgress, uSize; varying mediump float vA;
    void main() {
      float k = clamp(uProgress * 1.4 - aSeed * 0.4, 0.0, 1.0); k = k * k * (3.0 - 2.0 * k);
      vec4 mv = modelViewMatrix * vec4(mix(aStart, position, k), 1.0);
      gl_Position = projectionMatrix * mv;
      gl_PointSize = max(1.0, uSize / -mv.z);   // 単位は描画ピクセル。setPixelRatio の値を掛ける
      vA = 0.35 + 0.65 * k;
    }`,
  // 本体の FRAG を、uniform vec3 uColor と varying mediump float vA の宣言ごと使う（頂点側と同じ精度）。ShaderMaterial が付けるのは組み込みだけで、
  // uColor・uProgress・uSize は自分で宣言する（precision の重複は、実装時に確認する）
  fragmentShader: FRAG,
  transparent: true, depthWrite: false, premultipliedAlpha: true,   // 本体は乗算済みアルファで出している
  blending: dark ? THREE.AdditiveBlending : THREE.NormalBlending     // 本体と同じく、暗い地は加算、明るい地は通常の重ね
});
const scene = new THREE.Scene();
scene.add(new THREE.Points(geometry, material));
const camera = new THREE.PerspectiveCamera(46, 1, 0.1, 20);   // 縦の視野角。本体の 0.4 rad に近い値
camera.position.set(0, 0, 3.6);
const renderer = new THREE.WebGLRenderer({ antialias: false, alpha: true, powerPreference: 'low-power' });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
// 描画ループ・止める条件・動きを減らす設定での静止・WebGL が無いときの層 1 は、本体と同じ構造にする
</script>
```

粒子が減らせない・端末の差が大きいときの次の手は、粒子の位置の更新を GPU にまとめる設計（S112 の GPGPU）だが、専用の設計が要り、本 skill の到達点を超える（本 skill の判断）。
