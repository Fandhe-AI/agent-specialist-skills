# 例: 告知ページのヒーロー背景を、シェーダーのグラデーションにする（試飲会の告知）: コード断片

[shader-gradient-background.md](../shader-gradient-background.md) の「コード断片」の節を分けた。

外部のライブラリ・スクリプト・フォント・計測は使わない。素の WebGL（WebGL 1）で、全面の長方形に 1 本のフラグメントシェーダーを掛ける。動かす条件は `update()` の 1 か所に集めた。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Moss &amp; Tide 春の試飲会</title>
<style>
  :root {
    color-scheme: light dark;
    --bg: #f6f4ee; --fg: #1d2b28;
    --ink: #f4f7f2;               /* ヒーロー上の文字色（ライトでもダークでも同じ） */
  }
  @media (prefers-color-scheme: dark) { :root { --bg: #101a18; --fg: #e8eee9; } }
  * { box-sizing: border-box; }
  body { margin: 0; background: var(--bg); color: var(--fg); font: 16px/1.7 system-ui, sans-serif; }
  .hero {
    position: relative; isolation: isolate; overflow: hidden;
    min-height: 70vh; min-height: 70svh;
    display: grid; align-content: end; gap: 0.75rem;
    padding: clamp(1.25rem, 5vw, 4rem);
    color: var(--ink);
    /* 層 1: WebGL が使えない・動かさないときの静止の代替。シェーダーと同じ 3 色 */
    background: linear-gradient(135deg, #0b3a35, #0e4a63 55%, #1d5e50);
  }
  .hero canvas { position: absolute; inset: 0; width: 100%; height: 100%; z-index: -1; display: block; }
  .hero.no-gl canvas { display: none; }
  .hero h1 { margin: 0; font-size: clamp(1.75rem, 6vw, 3.5rem); line-height: 1.2; overflow-wrap: anywhere; }
  .hero p { margin: 0; max-width: 36em; }
  .btn { justify-self: start; padding: 0.75rem 1.5rem; background: var(--ink); color: #0b3a35;
         font-weight: 700; text-decoration: none; border-radius: 0.25rem; }
  #motion-toggle { position: absolute; top: 1rem; right: 1rem; padding: 0.5rem 0.75rem; font: inherit; font-size: 0.875rem;
                   color: var(--ink); background: rgb(0 0 0 / 0.35); border: 1px solid var(--ink); border-radius: 0.25rem; }
  #motion-toggle .state { display: inline-block; margin-left: 0.625rem; padding-left: 0.625rem; border-left: 1px solid var(--ink); }   /* 状態の文字。塗りの有無では示さない */
  #motion-toggle .state::before { content: "動いている\A止めている"; display: block; height: 0; overflow: hidden; visibility: hidden; white-space: pre; }   /* 幅を長い方に固定する（書体で幅がずれても押しても動かない）。基準線は実際の文字の行 */
  main { max-width: 40rem; margin: 0 auto; padding: 2rem 1.25rem 4rem; }
</style>
</head>
<body>
<header class="hero" id="hero">
  <canvas aria-hidden="true"></canvas>
  <button type="button" id="motion-toggle" aria-pressed="true">背景を動かす<span class="state" aria-hidden="true">動いている</span></button>
  <h1>Moss &amp; Tide 春の試飲会</h1>
  <p>4 月 19 日（土）13:00〜16:00。定期便の新茶 6 種を、淹れたてで飲み比べる。</p>
  <a class="btn" href="#apply">参加を申し込む</a>
</header>
<main>
  <h2 id="apply">申し込み</h2>
  <p>定員 24 名。定期便のお客さま優先で、空きがあれば一般の方も参加できる。</p>
</main>
<script>
(() => {
  const hero = document.getElementById('hero');
  const canvas = hero.querySelector('canvas');
  const toggle = document.getElementById('motion-toggle');
  const toggleState = toggle.querySelector('.state');
  const reduce = matchMedia('(prefers-reduced-motion: reduce)');
  const MAX_DPR = 1;      // 描画の DPR の上限（本 skill の目安。出典なし）
  const SCALE = 0.5;      // CSS ピクセルに対する描画解像度の倍率（本 skill の目安。出典なし）
  const FREEZE_AT = 4;    // 動きを減らす設定のとき静止させる時刻（秒）

  const VERT = 'attribute vec2 aPos; void main(){ gl_Position = vec4(aPos, 0.0, 1.0); }';
  const FRAG = `
#ifdef GL_FRAGMENT_PRECISION_HIGH
precision highp float;
#else
precision mediump float;
#endif
uniform vec2 uRes;
uniform vec3 uPhA, uPhB;                    // 時間の位相。JS（倍精度）で 2π の剰余にしてから渡す（時間そのものを渡すと、長く開くほど mediump の精度が落ちる）
const vec3 A = vec3(0.043, 0.227, 0.208);   // #0b3a35
const vec3 B = vec3(0.055, 0.290, 0.388);   // #0e4a63
const vec3 C = vec3(0.114, 0.369, 0.314);   // #1d5e50
void main() {
  vec2 p = gl_FragCoord.xy / uRes.y;        // 高さを 1 とする座標（横長でも歪まない）
  vec2 q = p * 1.6;
  q += 0.35 * vec2(sin(q.y * 2.3 + uPhA.x), sin(q.x * 2.1 - uPhA.y));
  q += 0.20 * vec2(sin(q.y * 4.1 - uPhA.z), sin(q.x * 3.7 + uPhB.x));
  float f = 0.5 + 0.5 * sin(q.x * 2.2 + q.y * 1.4 + uPhB.y);
  float g = 0.5 + 0.5 * sin(q.y * 2.6 - q.x * 0.9 - uPhB.z);
  gl_FragColor = vec4(mix(mix(A, B, f), C, g * 0.6), 1.0);
}`;

  let gl = null, uRes, uPhA, uPhB, raf = 0, last = 0, time = FREEZE_AT;
  let inView = true, pageVisible = !document.hidden, userPaused = false, lost = false;

  function compile(type, src) {
    const s = gl.createShader(type);
    gl.shaderSource(s, src); gl.compileShader(s);
    if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(s));
    return s;
  }
  function build() {                          // 資源の作成。context が戻ったときも呼ぶ
    const prog = gl.createProgram();
    gl.attachShader(prog, compile(gl.VERTEX_SHADER, VERT));
    gl.attachShader(prog, compile(gl.FRAGMENT_SHADER, FRAG));
    gl.linkProgram(prog);
    if (!gl.getProgramParameter(prog, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(prog));
    gl.useProgram(prog);
    gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 1, -1, -1, 1, 1, 1]), gl.STATIC_DRAW);
    const loc = gl.getAttribLocation(prog, 'aPos');
    gl.enableVertexAttribArray(loc);
    gl.vertexAttribPointer(loc, 2, gl.FLOAT, false, 0, 0);
    uRes = gl.getUniformLocation(prog, 'uRes');
    uPhA = gl.getUniformLocation(prog, 'uPhA');
    uPhB = gl.getUniformLocation(prog, 'uPhB');
    resize();
  }
  function resize() {
    const k = Math.min(window.devicePixelRatio || 1, MAX_DPR) * SCALE;
    canvas.width = Math.max(1, Math.round(canvas.clientWidth * k));
    canvas.height = Math.max(1, Math.round(canvas.clientHeight * k));
    gl.viewport(0, 0, canvas.width, canvas.height);
    draw();
  }
  function draw() {
    gl.uniform2f(uRes, canvas.width, canvas.height);
    const ph = (k) => (time * k) % (2 * Math.PI);   // 各項の位相（時間 × 係数）を、JS で 2π の剰余にする
    gl.uniform3f(uPhA, ph(0.21), ph(0.17), ph(0.13));
    gl.uniform3f(uPhB, ph(0.19), ph(0.10), ph(0.08));
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
  }
  function loop(now) {
    raf = requestAnimationFrame(loop);
    time += Math.max(0, Math.min((now - last) / 1000, 0.1)); last = now;   // 負の値（古い時刻）と長い空白は進めない
    draw();
  }
  function update() {                         // 動かす条件は 1 か所に集める
    const run = gl && !lost && !reduce.matches && !userPaused && inView && pageVisible;
    if (run && !raf) { last = performance.now(); raf = requestAnimationFrame(loop); }
    if (!run && raf) { cancelAnimationFrame(raf); raf = 0; }
    if (gl && !lost && reduce.matches) { time = FREEZE_AT; draw(); }   // 置き換え: 1 フレームだけ描いて静止
    toggle.hidden = !gl || lost || reduce.matches;
  }

  gl = canvas.getContext('webgl', { antialias: false, alpha: false, depth: false, stencil: false, powerPreference: 'low-power' });
  if (gl) {
    try { build(); } catch (e) { gl = null; }
  }
  if (!gl) { hero.classList.add('no-gl'); toggle.hidden = true; return; }

  new ResizeObserver(resize).observe(canvas);
  new IntersectionObserver((entries) => { inView = entries[entries.length - 1].isIntersecting; update(); }).observe(hero);   // 記録は最後を採る
  document.addEventListener('visibilitychange', () => { pageVisible = !document.hidden; update(); });
  reduce.addEventListener('change', update);
  toggle.addEventListener('click', () => {
    userPaused = !userPaused;
    toggle.setAttribute('aria-pressed', String(!userPaused));   // ラベルは固定。支援技術へは aria-pressed で示す
    toggleState.textContent = userPaused ? '止めている' : '動いている';   // 目には、同じ値から作った文字で示す（ずれない）
    update();
  });
  canvas.addEventListener('webglcontextlost', (e) => {
    e.preventDefault();                       // 復帰を許す
    lost = true; update();                    // update() が描画ループを止め、ボタンを隠す
    hero.classList.add('no-gl');
  });
  canvas.addEventListener('webglcontextrestored', () => {
    try { build(); lost = false; hero.classList.remove('no-gl'); update(); } catch (e) { /* 代替のまま */ }
  });
  update();
})();
</script>
</body>
</html>
```

仕様との突き合わせ: 描画の解像度は「clientWidth × min(DPR, 1) × 0.5」で、ResizeObserver で測り直す。320 px の幅でも、横にはみ出さない（見出しは `overflow-wrap: anywhere`）。乱数もノイズ関数も使わない。

### ライブラリを使う場合

three.js を使うと、描画の枠組み（レンダラー・シーン）が整う。ただし本例は全面の長方形 1 枚で、ライブラリが足すものは少ない。使うなら、版を固定する。

- 版: three@0.187.0（r187。公開日 2026-10-30。S147、S148 は区分 R）。更新の頻度は取得していない。実装時に最新の版と移行の注意を確認する
- 手書きの GLSL を使うなら、`WebGLRenderer` と `ShaderMaterial` に固定する。`WebGLRenderer` は純粋な WebGL 2 の用途で推奨される（S41）。`WebGPURenderer` は、`ShaderMaterial` を使うカスタムの材質に対応していない（S40）
- CDN で読むなら、import map で版を明示する（S43）。import map には `integrity` のキーがあり、モジュールの完全性を確かめられる（S49）。外部のホストが乗っ取られると、悪意のあるコードが配られうる（S48）。実際に、CDN のドメインが買収されてマルウェアが配られた事例がある（S50。three.js の CDN の事例ではない）
- 版は完全な版番号で固定する。`@latest`・範囲指定（`@^0`・`@0`）・版の省略（`three`）・タグ名での指定は使わない。版を変えたら、ハッシュも計算し直す。ハッシュが合わないときに、`integrity` を外して回避しない（原因を調べ、ファイルを取り直す）
- r187 の `three.module.js` は `./three.core.js` を読み込む（2026-11-16 に取得したファイルで確認。出典なし）。完全性は 2 つの URL の両方に付ける。ハッシュは、`openssl dgst -sha384 -binary <ファイル> | openssl base64 -A` で計算し、`sha384-` を前に付ける
- ハッシュの照合: CDN から取得したファイルと、`npm pack three@0.187.0` で得た tarball の `package/build/` の同名のファイルから、それぞれ計算した。2 ファイルとも一致した（2026-11-16。出典なし）。取得元が同じ CDN だけでは、ファイルの固定にはなっても、真正性の確認にはならない。別の経路で照合する
- import map の `integrity` に対応しないブラウザでは、検証されずに読み込まれることがある（対応は互換表で確認する時点情報。本 skill は確認していない）。本番では、ファイルを自分のサーバーから配る（セルフホスト）か、ビルドで束ねる形を第一にし、CDN は補助にする。対応が確かでない環境では、層 1 の背景のまま、WebGL を読み込まない選択もある
- CSP を設けるサイトでは、インラインの `<script>` に nonce かハッシュが要る。`script-src` は、読み込み先を限る。本例の `<script>` はすべてインラインなので、取り込む先の CSP に合わせて書き換える
- npm とビルドツールで束ねるほうが、ほとんどの利用者に推奨される（S44）。版は `package.json` が記録する（S45）。ライセンスは MIT で、配るときは著作権表示を残す（S46）

未実行（本節のコードは描画を確かめていない）:

```html
<script type="importmap">
{
  "imports": { "three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js" },
  "integrity": {
    "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js": "sha384-T/E3B9AvPtLn5PKD7aTSFqizQcA4kHDfU0lub7u0fvM4w9BMGcSb3yI7r5LqMAMn",
    "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.core.js": "sha384-drH6BueSlcvoXCwAqWkNJvXwu2Ax3mnGOmZnIXaomedIw+uXSP9Bf/XIUINgLUW+"
  }
}
</script>
<script type="module">
import * as THREE from 'three';
const canvas = document.querySelector('#hero canvas');
const renderer = new THREE.WebGLRenderer({ canvas, antialias: false, powerPreference: 'low-power' });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1) * 0.5);   // 本体と同じ予算
const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
const material = new THREE.ShaderMaterial({
  uniforms: { uPhA: { value: new THREE.Vector3() }, uPhB: { value: new THREE.Vector3() }, uRes: { value: new THREE.Vector2(1, 1) } },   // 位相は本体の ph() で計算して渡す
  vertexShader: 'void main() { gl_Position = vec4(position.xy, 0.0, 1.0); }',
  // FRAG は、本体の GLSL の文字列定数を、この module に写して使う。uniform の宣言ごと使う。ShaderMaterial が付けるのは、position・projectionMatrix などの組み込みだけで、
  // uPhA・uPhB・uRes は自分で宣言する。precision の宣言が重ならないかは、実装時に確認する
  fragmentShader: FRAG
});
const scene = new THREE.Scene();
scene.add(new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material));
// 画面外・別タブ・動きを減らす設定で止める条件は、本体の update() と同じにする。描画は renderer.render(scene, camera)
</script>
```

ハッシュの値は、2026-11-16 に取得したファイルから計算した値で、ブラウザでの読み込みは確かめていない。対応するブラウザでは、値が合わないと読み込みを拒否する。そのときも層 1 の背景が見える構成にしておく。
