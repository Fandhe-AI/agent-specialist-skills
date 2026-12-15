# 例: 章ごとに形が変わる背景の 3D を、本文を読める形で作る（年次報告）: コード断片

[scroll-procedural-3d.md](../scroll-procedural-3d.md) の「コード断片」の節を分けた。

外部のライブラリ・スクリプト・フォント・計測は使わない。素の WebGL（WebGL 1）で、3 つの形を頂点属性に持ち、重みで混ぜる。スクロールのときだけ描き、補間が収束したら止める。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Orbit Almanac 年次報告</title>
<style>
  :root { color-scheme: light dark; --bg: #dad9f0; --fg: #1f1f24; --card: rgb(218 217 240 / 0.92); --line: #1f1f24; }
  @media (prefers-color-scheme: dark) { :root { --bg: #0b1020; --fg: #eef2ff; --card: rgb(11 16 32 / 0.9); --line: #a9c0ff; } }
  @media (prefers-reduced-motion: no-preference) { html { scroll-behavior: smooth; } }
  * { box-sizing: border-box; }
  body { margin: 0; background: var(--bg); color: var(--fg); font: 16px/1.7 system-ui, sans-serif; }
  /* 高さは lvh（大きいほうの画面の高さ）にする。モバイルのアドレスバーの出入りで canvas の大きさが変わらないようにするため */
  #bg { position: fixed; top: 0; left: 0; width: 100%; height: 100vh; height: 100lvh; z-index: -1; display: none; }
  html.gl #bg { display: block; }
  nav { position: sticky; top: 0; display: flex; flex-wrap: wrap; gap: 0.5rem 1.25rem; padding: 0.75rem 1.25rem; background: var(--card); }
  nav a { color: inherit; }
  section { min-height: 100vh; display: grid; align-content: center; padding: 2rem 1.25rem; }
  .card { max-width: 26rem; padding: 1.25rem 1.5rem; background: var(--card); border: 1px solid var(--line); border-radius: 0.5rem; }
  h2 { margin: 0 0 0.5rem; font-size: 1.5rem; line-height: 1.3; }
  .card p { margin: 0; }
  .still { display: block; width: 8rem; height: 8rem; margin-top: 1rem; color: var(--line); }   /* 層 1: 章ごとの静止図 */
  html.gl .still { display: none; }
  @media (min-width: 48rem) { section { padding-left: 4rem; } }
</style>
</head>
<body>
<canvas id="bg" aria-hidden="true"></canvas>
<nav aria-label="章の目次">
  <a href="#ch1">1 最初の観測</a><a href="#ch2">2 望遠鏡の更新</a><a href="#ch3">3 これからの計画</a>
</nav>
<main>
  <section id="ch1"><div class="card">
    <h2>1 最初の観測</h2>
    <p>この章は、観測所が最初の年に集めた記録をまとめる。背景の図は雰囲気を示す装飾で、数値は表さない。</p>
    <svg class="still" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
      <circle cx="50" cy="50" r="40"/><ellipse cx="50" cy="50" rx="40" ry="14"/><ellipse cx="50" cy="50" rx="14" ry="40"/>
    </svg>
  </div></section>
  <section id="ch2"><div class="card">
    <h2>2 望遠鏡の更新</h2>
    <p>この章は、望遠鏡を更新した経緯をまとめる。背景の図は、章ごとに形が変わる装飾で、記録の数を表さない。</p>
    <svg class="still" viewBox="0 0 100 100" fill="currentColor" aria-hidden="true">
      <rect x="10" y="60" width="12" height="30"/><rect x="28" y="40" width="12" height="50"/><rect x="46" y="20" width="12" height="70"/>
      <rect x="64" y="50" width="12" height="40"/><rect x="82" y="30" width="8" height="60"/>
    </svg>
  </div></section>
  <section id="ch3"><div class="card">
    <h2>3 これからの計画</h2>
    <p>この章は、次の観測計画をまとめる。背景の図は装飾で、軌道の実際の形を表さない。</p>
    <svg class="still" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
      <ellipse cx="50" cy="50" rx="18" ry="8" transform="rotate(-20 50 50)"/><ellipse cx="50" cy="50" rx="30" ry="14" transform="rotate(10 50 50)"/>
      <ellipse cx="50" cy="50" rx="42" ry="20" transform="rotate(40 50 50)"/>
    </svg>
  </div></section>
</main>
<script>
(() => {
  const canvas = document.getElementById('bg');
  const reduce = matchMedia('(prefers-reduced-motion: reduce)');
  const dark = matchMedia('(prefers-color-scheme: dark)');
  const small = matchMedia('(max-width: 640px), (pointer: coarse)');
  const N = small.matches ? 1200 : 3000;       // 点の数（本 skill の目安。出典なし）
  const MAX_DPR = 1.5;                         // 全画面 canvas なので低めに抑える（本 skill の目安）
  const root = document.documentElement;
  const sections = [...document.querySelectorAll('section')];

  const VERT = `
attribute vec3 aA; attribute vec3 aB; attribute vec3 aC;
uniform vec3 uW; uniform mat4 uMvp; uniform float uSize;
void main() {
  vec4 pos = uMvp * vec4(aA * uW.x + aB * uW.y + aC * uW.z, 1.0);
  gl_Position = pos;
  gl_PointSize = max(1.5, uSize / pos.w);
}`;
  const FRAG = `
precision mediump float;
uniform vec3 uColor;
void main() {
  float d = length(gl_PointCoord - 0.5);
  float a = 1.0 - smoothstep(0.2, 0.5, d);               // edge0 < edge1 の順で書く
  gl_FragColor = vec4(uColor * a, a);
}`;

  // 3 つの形を同じ点の数で作る（手続き的。乱数を使わない）
  const A = new Float32Array(N * 3), B = new Float32Array(N * 3), C = new Float32Array(N * 3);
  const GOLD = Math.PI * (3 - Math.sqrt(5));
  for (let i = 0; i < N; i++) {
    const y = 1 - 2 * (i + 0.5) / N, r = Math.sqrt(1 - y * y), th = i * GOLD;     // 球面（フィボナッチ格子）
    A.set([1.3 * r * Math.cos(th), 1.3 * y, 1.3 * r * Math.sin(th)], i * 3);
    const c = i % 100, gx = c % 10, gz = (c / 10) | 0, t = Math.floor(i / 100) / (N / 100);   // 10×10 の角柱
    const h = 0.4 + 1.6 * (0.5 + 0.5 * Math.sin(gx * 0.9 + gz * 0.6));
    B.set([(gx - 4.5) * 0.28, -0.9 + t * h, (gz - 4.5) * 0.28], i * 3);
    const k = i % 3, u = (Math.floor(i / 3) / (N / 3)) * Math.PI * 2, a = 0.55 + 0.3 * k, tilt = 0.5 * k - 0.4;   // 3 本の軌道
    C.set([a * 1.5 * Math.cos(u), a * 0.5 * Math.sin(u) * Math.sin(tilt), a * 1.1 * Math.sin(u) * Math.cos(tilt)], i * 3);
  }

  const DIST = [4.2, 5.8, 4.6];                // 章ごとのカメラ距離（本 skill の目安）。角柱は広がるので遠くする
  function mvp(angle, aspect, dist) {
    const f = 1 / Math.tan(0.4), n = 0.1, fa = 20, cy = Math.cos(angle), sy = Math.sin(angle), t = 0.45, ct = Math.cos(t), st = Math.sin(t);
    const R = [cy, st * sy, -ct * sy, 0,   0, ct, st, 0,   sy, -st * cy, ct * cy, 0,   0, 0, -dist, 1];
    const g = aspect < 1 ? f * aspect : f;      // 縦長の画面では横幅を基準にして、形がはみ出さないようにする
    const P = [g / aspect, 0, 0, 0,   0, g, 0, 0,   0, 0, (fa + n) / (n - fa), -1,   0, 0, 2 * fa * n / (n - fa), 0];
    const o = new Float32Array(16);
    for (let c = 0; c < 4; c++) for (let r = 0; r < 4; r++) { let s = 0; for (let k = 0; k < 4; k++) s += P[k * 4 + r] * R[c * 4 + k]; o[c * 4 + r] = s; }
    return o;
  }

  let gl = null, loc = {}, raf = 0, last = 0, target = 0, cur = 0, lost = false, lastW = 0, lastH = 0, mids = [];

  function compile(type, src) {
    const s = gl.createShader(type); gl.shaderSource(s, src); gl.compileShader(s);
    if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(s));
    return s;
  }
  function build() {
    const prog = gl.createProgram();
    gl.attachShader(prog, compile(gl.VERTEX_SHADER, VERT));
    gl.attachShader(prog, compile(gl.FRAGMENT_SHADER, FRAG));
    gl.linkProgram(prog);
    if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(prog));
    gl.useProgram(prog);
    for (const [name, data] of [['aA', A], ['aB', B], ['aC', C]]) {
      gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer()); gl.bufferData(gl.ARRAY_BUFFER, data, gl.STATIC_DRAW);
      const l = gl.getAttribLocation(prog, name); gl.enableVertexAttribArray(l); gl.vertexAttribPointer(l, 3, gl.FLOAT, false, 0, 0);
    }
    for (const u of ['uW', 'uMvp', 'uSize', 'uColor']) loc[u] = gl.getUniformLocation(prog, u);
    gl.enable(gl.BLEND);
    resize();
  }
  function resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, MAX_DPR);
    canvas.width = Math.max(1, Math.round(canvas.clientWidth * dpr));
    canvas.height = Math.max(1, Math.round(canvas.clientHeight * dpr));
    gl.viewport(0, 0, canvas.width, canvas.height);
    lastW = canvas.clientWidth; lastH = canvas.clientHeight;
    measure(); readScroll(); draw();           // 補間の位置（cur）は保つ。resize で形が飛ばないようにする
  }
  function measure() {                         // 章の位置は、レイアウトが変わったときだけ読む（スクロールのたびに読まない）
    mids = sections.map((s) => s.offsetTop + s.offsetHeight / 2);
  }
  function readScroll() {                      // スクロール位置 → 章の位置（0 から 2 の小数）
    const y = window.scrollY + window.innerHeight / 2;
    let p = 0;
    for (let i = 0; i < mids.length - 1; i++) if (y > mids[i]) p = i + Math.min(1, (y - mids[i]) / (mids[i + 1] - mids[i]));
    target = reduce.matches ? Math.round(p) : p;                 // 置き換え: 補間せず章の境目で切り替える
  }
  function draw() {
    const w = [0, 1, 2].map((i) => Math.max(0, 1 - Math.abs(cur - i)));
    gl.clearColor(0, 0, 0, 0); gl.clear(gl.COLOR_BUFFER_BIT);
    if (dark.matches) { gl.blendFunc(gl.ONE, gl.ONE); gl.uniform3f(loc.uColor, 0.55, 0.68, 1.0); }
    else { gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA); gl.uniform3f(loc.uColor, 0.122, 0.122, 0.141); }
    gl.uniform3f(loc.uW, w[0], w[1], w[2]);
    const dist = w[0] * DIST[0] + w[1] * DIST[1] + w[2] * DIST[2];
    gl.uniformMatrix4fv(loc.uMvp, false, mvp(0.4 + (reduce.matches ? 0 : cur * 0.6), canvas.width / canvas.height, dist));
    gl.uniform1f(loc.uSize, canvas.height * 0.012 * dist);   // 距離に比例させ、画面での点の大きさを一定にする
    gl.drawArrays(gl.POINTS, 0, N);
  }
  function frame(now) {                        // 動いている間だけ回し、収束したら止める（常時描画しない）
    raf = 0;
    const dt = Math.max(0, Math.min((now - last) / 1000, 0.1)); last = now;   // 負の値（古い時刻）は進めない
    cur += (target - cur) * Math.min(1, dt * 8);
    if (Math.abs(target - cur) < 0.002) cur = target;
    draw();
    if (cur !== target) raf = requestAnimationFrame(frame);
  }
  function schedule() {
    if (!gl || lost || raf) return;
    if (reduce.matches) { cur = target; draw(); return; }
    last = performance.now(); raf = requestAnimationFrame(frame);
  }

  gl = canvas.getContext('webgl', { antialias: false, depth: false, powerPreference: 'low-power' });
  if (gl) {
    root.classList.add('gl');                  // canvas を表示してから大きさを測る
    try { build(); cur = target; draw(); } catch (e) { gl = null; root.classList.remove('gl'); }
  }
  if (!gl) return;

  window.addEventListener('scroll', () => { readScroll(); schedule(); }, { passive: true });
  // canvas の大きさが変わったときだけ作り直す（縦横比を保つため）。アドレスバーの出入りは、lvh で canvas の大きさに影響しない
  const onResize = () => {
    measure();
    if (canvas.clientWidth !== lastW || canvas.clientHeight !== lastH) resize(); else readScroll();
    schedule();
  };
  window.addEventListener('resize', onResize);
  window.addEventListener('load', onResize);   // 書体・画像の読み込みで章の高さが変わるため
  reduce.addEventListener('change', () => { readScroll(); cur = target; draw(); });
  dark.addEventListener('change', () => draw());
  canvas.addEventListener('webglcontextlost', (e) => { e.preventDefault(); lost = true; cancelAnimationFrame(raf); raf = 0; root.classList.remove('gl'); });
  canvas.addEventListener('webglcontextrestored', () => {
    try { root.classList.add('gl'); build(); cur = target; draw(); lost = false; } catch (e) { root.classList.remove('gl'); }   // canvas を表示してから測る。失敗したら層 1 のまま
  });
})();
</script>
</body>
</html>
```

仕様との突き合わせ: 点の数は `N`（1,200 または 3,000）。`html.gl` のクラスで canvas を表示してから大きさを測る。`scroll-behavior: smooth` は、動きを減らす設定でないときだけ付けている。320 px の幅でも横にはみ出さない。

### ライブラリを使う場合

three.js の `Points` と `ShaderMaterial` で、同じ構造を作れる。補間の重みは `uniform` で渡し、3 つの形は `BufferGeometry` の属性に持つ。

- 版は three@0.187.0（r187。S147。S148 は区分 R）に固定する。`@latest`・範囲指定・版の省略・タグ名は使わない。import map で版を明示し（S43）、完全性は `integrity`（S49）。r187 の `three.module.js` は `./three.core.js` を読み込むので、両方の URL に付ける（2026-11-16 に取得したファイルで確認。出典なし）。ハッシュの値・別の経路での照合・`integrity` に対応しないブラウザの扱い・CSP は `../shader-gradient-background/code.md` の同名の小節にある。版を変えたらハッシュも計算し直し、合わなくても `integrity` を外さない
- 手書きの GLSL は `WebGLRenderer` に固定する（S40、S41）
- スクロールのときだけ描く方針は、three.js でも同じである。常時のループを回さない（S61）。three.js のマニュアルは、連続して描くのは電力の無駄だと述べる（S61）
- 使い終えた資源は自分で解放する（S60、S55）

未実行（本節のコードは描画を確かめていない）:

```html
<script type="module">
import * as THREE from 'three';                   // import map と integrity は上の注意のとおり
const geometry = new THREE.BufferGeometry();
geometry.setAttribute('position', new THREE.BufferAttribute(A, 3));   // 章 1 の形。A・B・C は本体の式で作る
geometry.setAttribute('aB', new THREE.BufferAttribute(B, 3));
geometry.setAttribute('aC', new THREE.BufferAttribute(C, 3));
const dark = matchMedia('(prefers-color-scheme: dark)').matches;
const material = new THREE.ShaderMaterial({
  uniforms: { uW: { value: new THREE.Vector3(1, 0, 0) }, uSize: { value: 40 }, uColor: { value: dark ? new THREE.Vector3(0.55, 0.68, 1.0) : new THREE.Vector3(0.122, 0.122, 0.141) } },   // 色は本体と同じ値（配色で切り替える）。THREE.Color は色空間の変換が入る
  vertexShader: `
    attribute vec3 aB; attribute vec3 aC; uniform vec3 uW; uniform float uSize;
    void main() {
      vec4 mv = modelViewMatrix * vec4(position * uW.x + aB * uW.y + aC * uW.z, 1.0);
      gl_Position = projectionMatrix * mv;
      gl_PointSize = max(1.5, uSize / -mv.z);
    }`,
  // FRAG は、本体の GLSL の文字列定数をこの module に写して使う。uniform vec3 uColor の宣言ごと使う。ShaderMaterial が付けるのは組み込みだけで、uW・uSize・uColor は自分で宣言する
  fragmentShader: FRAG,
  transparent: true, depthWrite: false, premultipliedAlpha: true,
  blending: dark ? THREE.AdditiveBlending : THREE.NormalBlending   // 本体と同じ
});
// scene・camera・Points の追加は `../particle-product-hero/code.md` の同名の節と同じ。カメラ距離は章ごとに変える
const renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('bg'), antialias: false, alpha: true, powerPreference: 'low-power' });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5));
// スクロールのときに uW を更新して renderer.render(scene, camera) を 1 回呼ぶ。収束するまで rAF で回し、止める
</script>
```
