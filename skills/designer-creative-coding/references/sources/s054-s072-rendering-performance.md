# designer-creative-coding 出典台帳: three.js・MDN・Khronos・web.dev による描画と性能の根拠（S54〜S72）

[sources.md](../sources.md) から分けた台帳の一部。S54〜S72 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S54 MDN

> While JPG and PNG are generally smaller over-the-wire, GPU compressed texture formats are smaller in GPU memory, and are faster to sample from. (This reduces texture memory bandwidth, which is precious on mobile.) However, compressed texture formats have worse quality than JPG, and are generally only acceptable for colors (not e.g., normals or coordinates).

- 媒体・日付: MDN「WebGL best practices」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md
- 備考: 圧縮テクスチャは GPU メモリで小さく速いが、画質が落ち、色だけに向く（法線や座標には不向き）

### S55 MDN

> Don't wait for the garbage collector/cycle collector to realize objects are orphaned and destroy them.

- 媒体・日付: MDN「WebGL best practices」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md
- 備考: GC を待たず、使い終えた WebGL オブジェクトを自分で削除する

### S56 three.js マニュアル（r187）

> Every Mesh you create and three.js represents 1 or more requests by the system to draw something. Drawing 2 things has more overhead than drawing 1 even if the results are the same

- 媒体・日付: three.js マニュアル「Optimize Lots of Objects」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/optimize-lots-of-objects.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md
- 備考: Mesh ごとに描画要求が増える。「2 つ描くのは 1 つより負荷が高い」という説明（原文に "and" の誤記あり。そのまま）

### S57 three.js ドキュメント（r187）

> The usage of 'InstancedMesh' will help you to reduce the number of draw calls and thus improve the overall rendering performance in your application.

- 媒体・日付: three.js docs「InstancedMesh」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/docs/pages/InstancedMesh.html.md
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 同じジオメトリ・マテリアルの多数のオブジェクトに InstancedMesh。draw call を減らす

### S58 three.js ドキュメント（r187）

> A component for providing a basic Level of Detail (LOD) mechanism. Every LOD level is associated with an object, and rendering can be switched between them at the distances specified. Typically you would create, say, three meshes, one for far away (low detail), one for mid range (medium detail) and one for close up (high detail).

- 媒体・日付: three.js docs「LOD」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/docs/pages/LOD.html.md
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md
- 備考: 距離に応じてメッシュを切り替える LOD の基本機構（遠景は低詳細）

### S59 three.js ドキュメント（r187）

> The loader supports Basis Universal GPU textures, which can be quickly transcoded to a wide variety of GPU texture compression formats.

- 媒体・日付: three.js docs「KTX2Loader」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/docs/pages/KTX2Loader.html.md
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: examples/distortion-gallery.md
- 備考: Basis Universal を端末対応の GPU 圧縮形式へ変換して読み込む。WASM の変換器を使うため、旧ブラウザでは使えない場合がある（同ページ）

### S60 three.js マニュアル（r187）

> It's important to highlight that these objects are not released automatically. Instead, the application has to use a special API in order to free such resources.

- 媒体・日付: three.js マニュアル「How to dispose of Objects」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/how-to-dispose-of-objects.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md
- 備考: ジオメトリ・マテリアル等が確保する WebGL 資源は自動では解放されない。dispose() を自分で呼ぶ

### S61 three.js マニュアル（r187）

> In that case rendering continuously is a waste of the devices power and if the user is on portable device it wastes the user's battery.

- 媒体・日付: three.js マニュアル「Rendering on Demand」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/rendering-on-demand.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: 動かない場面で毎フレーム描くのは電力の無駄。必要なときだけ描く

### S62 three.js マニュアル（r187）

> Even though this is becoming less and less of a problem, some devices or browsers may still not support WebGL 2.

- 媒体・日付: three.js マニュアル「WebGL Compatibility Check」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/webgl-compatibility-check.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / references/design-history.md
- 備考: WebGL 2 に非対応の端末が今も残りうる、と公式が述べる。検出して利用者へ伝える手順が同ページにある

### S63 MDN

> failIfMajorPerformanceCaveat A boolean value that indicates if a context will be created if the system performance is low or if no hardware GPU is available.

- 媒体・日付: MDN「HTMLCanvasElement: getContext()」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/getContext
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: ハードウェア GPU が無い・性能が低い環境では文脈の作成を失敗させるオプション。代替表示へ切り替える判定に使える

### S64 Khronos（WebGL 1.0 仕様）

> WebGL implementations use context lost and restored events to regulate power and memory consumption, regardless of the value of this attribute.

- 媒体・日付: registry.khronos.org/webgl/specs/latest/1.0/
- URL: https://registry.khronos.org/webgl/specs/latest/1.0/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: 実装は電力・メモリの調整に context lost / restored を使う。context lost は例外でなく通常の事象として扱う根拠

### S65 Khronos WebGL Wiki

> Unfortunately the GPU is a shared resource and as such there are times when it might be taken away from your program.

- 媒体・日付: Khronos WebGL Public Wiki「HandlingContextLost」（Wayback 2025-01-29 保存コピー。現行は wikis.khronos.org で、本環境では 403）
- URL: https://web.archive.org/web/20250129140616/https://www.khronos.org/webgl/wiki/HandlingContextLost
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: GPU は共有資源で、取り上げられうる。描画ループを止める等の手順が同ページにある

### S66 MDN

> There are two ways to determine the approximate amount of RAM a device has: use the Device Memory JavaScript API or accept Client Hints.

- 媒体・日付: MDN「Device Memory API」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/Device_Memory_API
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 端末の RAM の概算を JavaScript API か Client Hints で得る。同ページに「標準ではない」と書かれ、非対応ブラウザがある（時点情報）

### S67 MDN

> Non-standard: This feature is not standardized. We do not recommend using non-standard features in production, as they have limited browser support, and may change or be removed.

- 媒体・日付: MDN「Device Memory API」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/Device_Memory_API
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: Device Memory は標準化されていない。性能予算の判定に使うなら、非対応時の既定値を決める

### S68 three.js マニュアル（r187）

> OffscreenCanvas allows a web worker to render to a canvas. This is a way to offload heavy work, like rendering a complex 3D scene, to a web worker so as not to slow down the responsiveness of the browser.

- 媒体・日付: three.js マニュアル「OffscreenCanvas」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/offscreencanvas.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 重い 3D 描画をワーカーへ移す。同ページの「Chrome だけ」という記述は古く、現在の対応は MDN 等で確認する（時点情報）

### S69 Philip Walton・Barry Pollard（web.dev）

> To provide a good user experience, sites should strive to have Largest Contentful Paint of 2.5 seconds or less. To ensure you're hitting this target for most of your users, a good threshold to measure is the 75th percentile of page loads, segmented across mobile and desktop devices.

- 媒体・日付: web.dev「Largest Contentful Paint (LCP)」
- URL: https://web.dev/articles/lcp
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/shader-gradient-background.md
- 備考: LCP の良好な基準（2.5 秒以下、75 パーセンタイル）。3D の読み込みが LCP に影響しうる

### S70 Jeremy Wagner・Barry Pollard（web.dev）

> An INP below or at 200 milliseconds means a page has good responsiveness

- 媒体・日付: web.dev「Interaction to Next Paint (INP)」
- URL: https://web.dev/articles/inp
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: INP の良好な基準（200 ms 以下）。主スレッドを塞ぐ描画・初期化はここに響く

### S71 George Hastings（Unicorn Studio 作者・Codrops 寄稿）

> That flexibility comes with cost — more layers mean more draw calls, texture reads, and GPU work.

- 媒体・日付: Codrops「WebGL for Designers」2026-03-04（Wayback 保存コピー。自社ツールの紹介記事）
- URL: https://web.archive.org/web/20260304141614/https://tympanus.net/codrops/2026/03/04/webgl-for-designers-creating-interactive-shader-driven-graphics-directly-in-the-browser/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: レイヤー（描画パス）が増えると draw call・テクスチャ読み・GPU 作業が増える。自社ツールの解説で、一般の測定ではない

### S72 George Hastings

> Combined with a lightweight runtime (about 29kb gzipped) and automatic optimizations like pausing when out of view, performance becomes part of the design process.

- 媒体・日付: Codrops「WebGL for Designers」2026-03-04（Wayback 保存コピー。自社ツールの紹介記事）
- URL: https://web.archive.org/web/20260304141614/https://tympanus.net/codrops/2026/03/04/webgl-for-designers-creating-interactive-shader-driven-graphics-directly-in-the-browser/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 「画面外で止める」自動最適化と、性能を設計の一部として扱う姿勢（宣伝を含む）
