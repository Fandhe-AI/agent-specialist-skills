# 例: 既にある写真に、カーソルへ反応する歪みを足す（写真家のギャラリー）: コード断片

[distortion-gallery.md](../distortion-gallery.md) の「コード断片」の節を分けた。

外部のライブラリ・スクリプト・フォント・計測は使わない。素の WebGL（WebGL 1）で、写真 1 枚の板に歪みのフラグメントシェーダーを掛ける。写真は `<img>` から取り、画像が読めたとき・文脈が取れたときだけ canvas を足す。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Atelier Rin 写真集</title>
<style>
  :root { color-scheme: light dark; --bg: #cfd0d2; --fg: #1c1d20; --under: #b3b5b9; }
  @media (prefers-color-scheme: dark) { :root { --bg: #18191b; --fg: #e6e7e9; --under: #3a3c40; } }
  * { box-sizing: border-box; }
  body { margin: 0; background: var(--bg); color: var(--fg); font: 16px/1.7 system-ui, sans-serif; }
  main { max-width: 64rem; margin: 0 auto; padding: clamp(1rem, 4vw, 3rem); }
  h1 { margin: 0 0 1rem; font-size: clamp(1.5rem, 5vw, 2.25rem); line-height: 1.25; }
  .gallery { display: grid; gap: 1rem; margin: 0; padding: 0; list-style: none;
             grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)); }
  .shot { position: relative; display: block; aspect-ratio: 3 / 2; overflow: hidden;
          background: var(--under); color: inherit; }        /* 写真が無くても枠と下地は残る */
  .shot img, .shot canvas { position: absolute; inset: 0; width: 100%; height: 100%; display: block; object-fit: cover; }
  .shot canvas[hidden] { display: none; }
  .shot:focus-visible { outline: 3px solid currentColor; outline-offset: 3px; }
  .cap { margin: 0.25rem 0 0; font-size: 0.875rem; }
  /* 層 1: WebGL が無くても成り立つ、ごく小さな反応。動きを減らす設定では付けない */
  @media (prefers-reduced-motion: no-preference) {
    .shot img, .shot canvas { transition: filter 0.2s; }
    .shot:hover img, .shot:hover canvas { filter: brightness(1.08); }   /* canvas にも付ける（効果の出入りで明るさが跳ねない） */
  }
</style>
</head>
<body>
<main>
  <h1>Atelier Rin 写真集</h1>
  <ul class="gallery">
    <li>
      <a class="shot" href="photos/rin-01-1600.jpg">
        <img src="photos/rin-01-800.jpg" srcset="photos/rin-01-800.jpg 800w, photos/rin-01-1600.jpg 1600w"
             sizes="(min-width: 64rem) 20rem, (min-width: 40rem) 45vw, 100vw"
             width="1200" height="800" alt="朝の港。係留された小舟と、低い光" fetchpriority="high" decoding="async">
      </a>
      <p class="cap">朝の港</p>
    </li>
    <li>
      <a class="shot" href="photos/rin-02-1600.jpg">
        <img src="photos/rin-02-800.jpg" srcset="photos/rin-02-800.jpg 800w, photos/rin-02-1600.jpg 1600w"
             sizes="(min-width: 64rem) 20rem, (min-width: 40rem) 45vw, 100vw"
             width="1200" height="800" alt="雨上がりの石畳に映る街灯" loading="lazy" decoding="async">
      </a>
      <p class="cap">雨上がりの石畳</p>
    </li>
    <li>
      <a class="shot" href="photos/rin-03-1600.jpg">
        <img src="photos/rin-03-800.jpg" srcset="photos/rin-03-800.jpg 800w, photos/rin-03-1600.jpg 1600w"
             sizes="(min-width: 64rem) 20rem, (min-width: 40rem) 45vw, 100vw"
             width="1200" height="800" alt="窓辺の植物と午後の影" loading="lazy" decoding="async">
      </a>
      <p class="cap">窓辺の午後</p>
    </li>
  </ul>
</main>
<script>
(() => {
  const reduce = matchMedia('(prefers-reduced-motion: reduce)');   // 動きを減らす設定は、変わったときも見る
  const MAX_DPR = 2;                           // 描画 DPR の上限（本 skill の目安。出典なし）
  const PERIOD = 2 * Math.PI / 9;              // uTime の周期（シェーダーの sin の中の 9 に合わせる。巻き戻しても連続する）
  const IDLE_MS = 150;                         // マウスが止まってから、反応を終えるまでの時間

  // vUv の精度は、頂点とフラグメントで同じ文字列（prec）を使う。選んだ精度は、フラグメントの精度（highp が使えるか）に合わせる
  const vert = (prec) => `attribute vec2 aPos; varying ${prec} vec2 vUv; void main(){ vUv = aPos * 0.5 + 0.5; gl_Position = vec4(aPos, 0.0, 1.0); }`;
  // 精度は highp が使えるときだけ highp（テクスチャ座標が 1600 px の写真で mediump だと、1 画素ほどずれる。ほかの中間値は小さい）
  const frag = (prec) => `
precision ${prec} float;
uniform sampler2D uTex; uniform vec2 uPoint; uniform float uAmp, uTime, uAspect;
varying ${prec} vec2 vUv;
void main() {
  vec2 d = vUv - uPoint; d.x *= uAspect;
  float r = length(d);
  float wave = sin(r * 38.0 - uTime * 9.0) * exp(-r * 5.0) * uAmp;      // 波紋。中心から離れるほど減る
  vec2 dir = r > 0.0001 ? d / r : vec2(0.0);
  vec2 uv = vUv + vec2(dir.x / uAspect, dir.y) * wave * 0.03;
  gl_FragColor = texture2D(uTex, uv);
}`;

  // 写真 1 枚ぶんの効果。文脈は、画面に入った写真に 1 つずつ作り、解放しない（本例は最大 3 つ。数が多いギャラリーでは破棄の設計が要る）
  function Distort(link) {
    const img = link.querySelector('img');
    const canvas = document.createElement('canvas');
    canvas.setAttribute('aria-hidden', 'true');
    canvas.hidden = true;                      // 効果が出ている間だけ表示する（それ以外は img が見える）
    let gl, started = false, loc = {}, raf = 0, last = 0, amp = 0, hover = false, lastMove = 0, time = 0, pt = [0.5, 0.5], inView = false, ready = false;

    function compile(type, src) {
      const s = gl.createShader(type); gl.shaderSource(s, src); gl.compileShader(s);
      if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(s));
      return s;
    }
    function upload() {                        // 写真の解像度が変わったとき（srcset）も、同じ関数で作り直す
      gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
      gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, img);
    }
    function build() {
      const p = gl.createProgram();
      const hp = gl.getShaderPrecisionFormat(gl.FRAGMENT_SHADER, gl.HIGH_FLOAT);   // highp が使えるか
      const prec = hp && hp.precision > 0 ? 'highp' : 'mediump';
      gl.attachShader(p, compile(gl.VERTEX_SHADER, vert(prec)));
      gl.attachShader(p, compile(gl.FRAGMENT_SHADER, frag(prec)));
      gl.linkProgram(p);
      if (!gl.getProgramParameter(p, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(p));
      gl.useProgram(p);
      gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
      gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 1, -1, -1, 1, 1, 1]), gl.STATIC_DRAW);
      const l = gl.getAttribLocation(p, 'aPos'); gl.enableVertexAttribArray(l); gl.vertexAttribPointer(l, 2, gl.FLOAT, false, 0, 0);
      for (const u of ['uPoint', 'uAmp', 'uTime', 'uAspect']) loc[u] = gl.getUniformLocation(p, u);
      gl.bindTexture(gl.TEXTURE_2D, gl.createTexture());      // 2 のべき乗でない写真は CLAMP と LINEAR だけ
      upload();
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
    }
    function resize() {
      const dpr = Math.min(window.devicePixelRatio || 1, MAX_DPR);
      canvas.width = Math.max(1, Math.round(link.clientWidth * dpr));
      canvas.height = Math.max(1, Math.round(link.clientHeight * dpr));
      gl.viewport(0, 0, canvas.width, canvas.height);
    }
    function draw() {
      gl.uniform2f(loc.uPoint, pt[0], pt[1]); gl.uniform1f(loc.uAmp, amp);
      gl.uniform1f(loc.uTime, time); gl.uniform1f(loc.uAspect, canvas.width / canvas.height);
      gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
    }
    function rest() {                          // 効果を終える。canvas を隠して、写真（img）をそのまま見せる
      cancelAnimationFrame(raf); raf = 0;
      amp = 0; hover = false; canvas.hidden = true;
    }
    function frame(now) {                      // 効果が出ている間だけ回す
      raf = 0;
      if (reduce.matches || !inView || document.hidden) { rest(); return; }
      const dt = Math.max(0, Math.min((now - last) / 1000, 0.1)); last = now;   // 負の値（古い時刻）は進めない
      time = (time + dt) % PERIOD;
      if (hover && now - lastMove > IDLE_MS) hover = false;                    // カーソルが止まったら、反応を減衰させて止める
      if (!hover) amp *= Math.exp(-dt * 5);
      if (amp < 0.01 && !hover) { rest(); return; }
      draw();
      raf = requestAnimationFrame(frame);
    }
    function kick() {
      if (!ready || reduce.matches) return;
      if (canvas.hidden) { draw(); canvas.hidden = false; }   // 隠れているときだけ、表示する前に 1 回描く（前の状態が見えないように）
      if (!raf) { last = performance.now(); raf = requestAnimationFrame(frame); }
    }
    function ripple(x, y) { pt = [x, y]; amp = 1; kick(); }
    function pos(e) { const r = link.getBoundingClientRect(); return [(e.clientX - r.left) / r.width, 1 - (e.clientY - r.top) / r.height]; }

    async function start() {
      started = true;
      try {
        await img.decode();                    // 画像が無い・壊れているときは例外 → 層 0 のまま
        gl = canvas.getContext('webgl', { antialias: false, depth: false, powerPreference: 'low-power' });
        if (!gl) return;                       // WebGL が使えない: 層 0 のまま
        link.appendChild(canvas); resize(); build(); ready = true;
      } catch (e) { canvas.remove(); return; }
      new ResizeObserver(() => { resize(); if (!canvas.hidden) draw(); }).observe(link);
      img.addEventListener('load', () => { if (ready) { upload(); if (!canvas.hidden) draw(); } });   // srcset の切り替え
      canvas.addEventListener('webglcontextlost', (e) => { e.preventDefault(); ready = false; rest(); });
      canvas.addEventListener('webglcontextrestored', () => { try { resize(); build(); ready = true; } catch (e) { /* img のまま */ } });
      link.addEventListener('pointermove', (e) => { if (e.pointerType === 'mouse') { hover = true; lastMove = performance.now(); pt = pos(e); amp = 1; kick(); } });
      link.addEventListener('pointerleave', () => { hover = false; });
      link.addEventListener('pointerdown', (e) => { if (e.pointerType !== 'mouse') ripple(...pos(e)); });   // タッチはタップ時の 1 回だけ
      link.addEventListener('focus', () => { if (link.matches(':focus-visible')) ripple(0.5, 0.5); });       // キーボードも 1 回だけ
    }
    new IntersectionObserver((entries) => {
      inView = entries[entries.length - 1].isIntersecting;                      // 記録は最後を採る
      if (!inView) rest();                                                      // 画面外へ出たら、歪んだ状態を残さない
      else if (!started && !reduce.matches) start();
    }).observe(link);
    document.addEventListener('visibilitychange', () => { if (document.hidden) rest(); });
    reduce.addEventListener('change', () => { if (reduce.matches) rest(); else if (inView && !started) start(); });
  }
  document.querySelectorAll('.shot').forEach(Distort);
})();
</script>
</body>
</html>
```

ローカルで確かめるときは、ファイルを `file://` で開かず、`http://127.0.0.1` などで配る（`file://` の写真は、`texImage2D` が SecurityError になり、効果が出ず、層 0 のままになる）。

仕様との突き合わせ: テクスチャは 2 のべき乗でない写真に合わせ、`CLAMP_TO_EDGE` と `LINEAR` だけにしている。canvas の解像度は「リンクの大きさ × min(DPR, 2)」。写真の縦横比は 3:2 で枠と一致するので、シェーダーで `object-fit` を再現していない。写真の縦横比が枠と違う場合は、座標の変換を足す。

### ライブラリを使う場合

three.js の `TextureLoader` と `PlaneGeometry`・`ShaderMaterial` でも作れる。ただし、本例は 1 枚の板に 1 本のシェーダーで、ライブラリが足すものは少ない。

- 版は three@0.187.0（r187。S147。S148 は区分 R）に固定する。`@latest`・範囲指定・版の省略・タグ名は使わない。import map で版を明示し（S43）、完全性は `integrity`（S49）。r187 の `three.module.js` は `./three.core.js` を読み込むので、両方の URL に付ける（2026-11-16 に取得したファイルで確認。出典なし）。ハッシュの値・別の経路での照合・`integrity` に対応しないブラウザの扱い・CSP は `../shader-gradient-background/code.md` の同名の小節にある。版を変えたらハッシュも計算し直し、合わなくても `integrity` を外さない
- 手書きの GLSL は `WebGLRenderer` に固定する（S40、S41）
- 写真のテクスチャは、`texture.dispose()` で解放する（S60）。本体は解放しないので、この点は本体より進んでいる。GPU 圧縮（KTX2。S59）は、写真では画質が落ちる（S54）
- 別のオリジンの写真を使うときは、`TextureLoader` の `setCrossOrigin` と、配信側の CORS の許可が要る（出典なし）

未実行（本節のコードは描画を確かめていない）:

```html
<script type="module">
import * as THREE from 'three';                   // import map と integrity は上の注意のとおり
const loader = new THREE.TextureLoader();
loader.load(img.currentSrc, (texture) => {
  const material = new THREE.ShaderMaterial({
    uniforms: { uTex: { value: texture }, uPoint: { value: new THREE.Vector2(0.5, 0.5) }, uAmp: { value: 0 }, uTime: { value: 0 }, uAspect: { value: 1.5 } },
    vertexShader: 'varying highp vec2 vUv; void main() { vUv = uv; gl_Position = vec4(position.xy, 0.0, 1.0); }',
    // 本体の frag(prec) の結果を、uniform の宣言ごと使う。ShaderMaterial が付けるのは組み込みだけで、uTex・uPoint・uAmp・uTime・uAspect は自分で宣言する。
    // テクスチャの色空間の変換は入れない（本体と同じ見え方にするため）。frag は本体の GLSL の関数をこの module に写す
    fragmentShader: frag('highp')   // highp の有無の確認は、本体の getShaderPrecisionFormat と同じにする
  });
  const scene = new THREE.Scene();
  scene.add(new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material));
  // 効果が残っている間だけ renderer.render(scene, camera)。止んだら止める。文脈の喪失・動きを減らす設定は本体と同じ
});
</script>
```
