# designer-creative-coding 出典台帳: Flash への批判・WebGL と WebGPU の標準化・three.js と MDN の仕様（S23〜S53）

[sources.md](../sources.md) から分けた台帳の一部。S23〜S53 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S23 Jakob Nielsen

> About 99% of the time, the presence of Flash on a website constitutes a usability disease.

- 媒体・日付: NN/g「Flash: 99% Bad」2000-10-29
- URL: https://www.nngroup.com/articles/flash-99-percent-bad/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: Flash 期の最も有名な批判。「驚き」の技術が使い勝手を損なう、という構図は WebGL 期にも繰り返す。2000 年の Flash への批判であり、WebGL への批判ではない

### S24 Jakob Nielsen

> First, Flash encourages gratuitous animation: Since we can make things move, why not make things move?

- 媒体・日付: NN/g「Flash: 99% Bad」2000-10-29
- URL: https://www.nngroup.com/articles/flash-99-percent-bad/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 「動かせるから動かす」という動機への批判。動きの原則は designer-interaction の領分だが、WebGL でも同じ誘惑が起きる

### S25 Jakob Nielsen

> many Flash designers decrease the granularity of user control and revert to presentation styles that resemble television rather than interactive media.

- 媒体・日付: NN/g「Flash: 99% Bad」2000-10-29
- URL: https://www.nngroup.com/articles/flash-99-percent-bad/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md / references/design-history.md
- 備考: 利用者の操作の自由度を下げ、テレビのような提示に戻る失敗。スクロールに完全に縛る WebGL 体験と同じ構造

### S26 Steve Jobs（Apple 公式の公開書簡）

> Flash was created during the PC era – for PCs and mice. Flash is a successful business for Adobe, and we can understand why they want to push it beyond PCs. But the mobile era is about low power devices, touch interfaces and open web standards – all areas where Flash falls short.

- 媒体・日付: Apple「Thoughts on Flash」2010-04（Wayback の保存コピー。apple.com の現行 URL は 404）
- URL: https://web.archive.org/web/20110101132035/http://www.apple.com/hotnews/thoughts-on-flash/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: Flash 衰退の理由として Apple が公に述べたもの。Apple の利害を含む主張。Adobe が反論したと報じられている（検索結果の要約による。原文は未取得）。本台帳の Adobe の文と併読する。書簡の本文に日付は無く、2010 年・2010-04-29 という日付は報道（検索結果）による

### S27 Steve Jobs（同書簡）

> Flash was designed for PCs using mice, not for touch screens using fingers.

- 媒体・日付: Apple「Thoughts on Flash」2010-04（Wayback の保存コピー。apple.com の現行 URL は 404）
- URL: https://web.archive.org/web/20110101132035/http://www.apple.com/hotnews/thoughts-on-flash/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: ホバーに頼る設計はタッチで壊れる、という指摘。WebGL の「マウスに反応する」演出にも当てはまる

### S28 Adobe コミュニケーションチーム（公式ブログ）

> as open standards like HTML5, WebGL and WebAssembly have matured over the past several years, most now provide many of the capabilities and functionalities that plugins pioneered and have become a viable alternative for content on the web.

- 媒体・日付: Adobe 公式ブログ「Flash & the Future of Interactive Content」2017-07-25（Wayback 2020-12-31 保存コピー）
- URL: https://web.archive.org/web/20201231214113/https://blog.adobe.com/en/publish/2017/07/25/adobe-flash-update.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: Adobe 自身が、WebGL を含む標準が Flash の代替になったと述べた。2020 年末での配布終了を同記事で予告

### S29 Adobe コミュニケーションチーム

> we will stop updating and distributing the Flash Player at the end of 2020

- 媒体・日付: Adobe 公式ブログ「Flash & the Future of Interactive Content」2017-07-25（Wayback 2020-12-31 保存コピー）
- URL: https://web.archive.org/web/20201231214113/https://blog.adobe.com/en/publish/2017/07/25/adobe-flash-update.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: Flash Player の更新・配布の終了時期（2020 年末）

### S30 Tyler Hobbs

> Historically, generative art had some typical qualities that were taken for granted. First, there was almost always a "curation" step. The artist could generate as many outputs as they pleased and then filter those down to a small set of favorites.

- 媒体・日付: tylerxhobbs.com「The Rise of Long-Form Generative Art」
- URL: https://www.tylerxhobbs.com/words/the-rise-of-long-form-generative-art
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/generative-poster.md / references/design-history.md
- 備考: 従来の生成芸術には「多数を出力して少数を選ぶ」キュレーションの段階があった、という指摘。Web に生成物を出すと、閲覧者ごとの出力を作者が選べない。この含意は本 skill の整理（推測）

### S31 Khronos Group（プレスリリース）

> 3rd March, 2011 – Game Developers Conference, San Francisco – The KhronosTM Group today released the final WebGLTM 1.0 specification to enable hardware-accelerated 3D graphics in HTML5 Web browsers without the need for plug-ins.

- 媒体・日付: Khronos「Khronos Releases Final WebGL 1.0 Specification」2011-03-03（Wayback 2013-01-14 保存コピー）
- URL: https://web.archive.org/web/20130114152325/http://www.khronos.org/news/press/khronos-releases-final-webgl-1.0-specification
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: WebGL 1.0 の公開日（GDC・サンフランシスコ）。OpenGL ES 2.0 の JavaScript 結合であることも同文に書かれている

### S32 Khronos WebGL ワーキンググループ

> Now, with support for WebGL 2.0 in Safari 15 for both macOS and iOS, we’re happy to report that “compatible browsers” includes pretty much all of them.

- 媒体・日付: Khronos ブログ「WebGL 2.0 Achieves Pervasive Support from all Major Web Browsers」2022-02-09（Wayback 2026-10-14 保存コピー）
- URL: https://web.archive.org/web/20261014074649/https://www.khronos.org/blog/webgl-2-achieves-pervasive-support-from-all-major-web-browsers
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: WebGL 2.0 が主要ブラウザで揃った時期（Safari 15 で iOS・macOS が対応）。対応状況は 2022 年時点の記述

### S33 MDN

> WebGL (Web Graphics Library) is a JavaScript API for rendering high-performance interactive 3D and 2D graphics within any compatible web browser without the use of plug-ins.

- 媒体・日付: MDN「WebGL: 2D and 3D graphics for the web」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: WebGL の定義。OpenGL ES 2.0 に近い API という説明が同ページに続く

### S34 François Beaufort（web.dev ブログ）

> WebGPU —the powerful API for running high-performance 3D graphics and general-purpose GPU computations—is officially supported across Chrome, Edge, Firefox, and Safari.

- 媒体・日付: web.dev「WebGPU is now supported in major browsers」2025-11-25
- URL: https://web.dev/blog/webgpu-supported-major-browsers
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: WebGPU が 4 ブラウザで対応した、という公式の表明（2025-11 時点）。対応 OS・端末の範囲は次の項目

### S35 François Beaufort（同記事）

> Safari: WebGPU is available in macOS Tahoe 26, iOS 26, iPadOS 26, and visionOS 26.

- 媒体・日付: web.dev「WebGPU is now supported in major browsers」2025-11-25
- URL: https://web.dev/blog/webgpu-supported-major-browsers
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: Safari の対応範囲。Firefox は Windows と macOS Tahoe の ARM64 まで、Linux・Android・Intel Mac は「進行中」と同記事にある。対応状況は 2025-11 時点で、2026-11-15 時点の現況は未確認

### S36 François Beaufort（同記事）

> Support for Linux, Android, and Intel-based Macs is in progress.

- 媒体・日付: web.dev「WebGPU is now supported in major browsers」2025-11-25
- URL: https://web.dev/blog/webgpu-supported-major-browsers
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: Firefox の未対応範囲（2025-11 時点）。出荷時は WebGL 2 への代替を前提にする根拠

### S37 W3C GPU for the Web ワーキンググループ

> Candidate Recommendation Draft, 15 September 2026

- 媒体・日付: w3.org/TR/webgpu/
- URL: https://www.w3.org/TR/webgpu/
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: WebGPU 仕様の文書状態（2026-09-15 の Candidate Recommendation Draft。取得は 2026-11-15）。仕様は更新されうる

### S38 three.js マニュアル（r187）

> If a device/browser doesn't support WebGPU, the renderer can automatically fall back to using a WebGL 2 backend.

- 媒体・日付: three.js マニュアル「WebGPURenderer」（リリース r187、2026-10-30 のタグ）
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/webgpurenderer.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: WebGPURenderer は WebGPU 非対応端末で WebGL 2 に自動で代替する、という公式の説明

### S39 three.js マニュアル（r187）

> The renderer itself is still in an experimental state although its maturity level has been greatly improved in the last years. Still, depending on your application and scene setup, you will encounter missing features or a better performance with `WebGLRenderer`.

- 媒体・日付: three.js マニュアル「WebGPURenderer」（リリース r187、2026-10-30 のタグ）
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/webgpurenderer.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / references/design-history.md
- 備考: WebGPURenderer は実験段階で、場合によっては WebGLRenderer のほうが速いと公式が述べる（r187 時点）

### S40 three.js マニュアル（r187）

> Custom materials based on `ShaderMaterial`, `RawShaderMaterial` and modifications of built-in materials via `onBeforeCompile()` are not supported in `WebGPURenderer`. This part of your application must be ported to node materials and TSL.

- 媒体・日付: three.js マニュアル「WebGPURenderer」（リリース r187、2026-10-30 のタグ）
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/webgpurenderer.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: ShaderMaterial・RawShaderMaterial・onBeforeCompile は WebGPURenderer で動かず、TSL への移植が要る。手書き GLSL を使う例は WebGLRenderer 固定になる

### S41 three.js マニュアル（r187）

> `WebGLRenderer` is still maintained and the recommended choice for pure WebGL 2 applications.

- 媒体・日付: three.js マニュアル「WebGPURenderer」（リリース r187、2026-10-30 のタグ）
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/webgpurenderer.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: WebGL 2 だけのアプリには WebGLRenderer が推奨。大きな新機能は WebGPURenderer 側に集まる、とも書かれている

### S42 Zurb Radar（ニュース記事）

> The Cerebrium team shipped in WebGL, not WebGPU, because the newer path took close to twenty seconds to compile shaders on their reference machine.

- 媒体・日付: Zurb Radar「Your award-winning site might be locking people out」2026-07-25（News Brief）
- URL: https://radar.zurb.com/article/your-award-winning-site-might-be-locking-people-out
- 取得日: 2026-11-15
- 検証区分: C
- 使用箇所: SKILL.md
- 備考: WebGPU のシェーダーコンパイルが約 20 秒かかり WebGL で出荷した、という第二次の報告。Cerebrium 側の一次記述は未取得。個別の事例で、一般化しない

### S43 three.js マニュアル（r187）

> with an actual version of three.js, like "v0.149.0"

- 媒体・日付: three.js マニュアル「Installation」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/installation.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: CDN の import map では <version> を実際の版に置き換える、という指示。版を固定する根拠

### S44 three.js マニュアル（r187）

> Installing from the [link:https://www.npmjs.com/ npm package registry] and using a [link:https://eloquentjavascript.net/10_modules.html#h_zWTXAU93DC build tool] is the recommended approach for most users — the more dependencies your project needs, the more likely you are to run into problems that the static hosting cannot easily resolve.

- 媒体・日付: three.js マニュアル「Installation」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/installation.html
- 取得日: 2026-11-16
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: npm とビルドツールが「ほとんどの利用者に推奨」の方法。CDN の取り込みは代替の選択肢として書かれている

### S45 three.js マニュアル（r187）

> npm uses package.json to describe which versions of each dependency you've installed.

- 媒体・日付: three.js マニュアル「Installation」
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/manual/pages/installation.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: package.json が導入した版を記録する。版固定の基本

### S46 three.js リポジトリ（LICENSE）

> The MIT License Copyright © 2010-2026 three.js authors Permission is hereby granted, free of charge

- 媒体・日付: github.com/mrdoob/three.js の LICENSE（タグ r187）
- URL: https://raw.githubusercontent.com/mrdoob/three.js/r187/LICENSE
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: three.js は MIT。再配布時は著作権表示と許諾表示を残す

### S47 MDN

> is a security feature that enables browsers to verify that resources they fetch (for example, from a CDN) are delivered without unexpected manipulation.

- 媒体・日付: MDN「Subresource Integrity」
- URL: https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: SRI の定義。CDN から取る資源の改ざん検知

### S48 MDN

> This comes with a risk, in that if an attacker gains control of the third-party host, then they can inject arbitrary malicious content into its files (or replace the files completely).

- 媒体・日付: MDN「Subresource Integrity」
- URL: https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / examples/shader-gradient-background.md
- 備考: 外部ホストを信頼する危険（乗っ取られると任意の悪意あるコードを注入できる）

### S49 MDN

> You can use the integrity key to provide mapping for module integrity metadata. This enables you to ensure the integrity of dynamically or statically imported modules.

- 媒体・日付: MDN「<script type="importmap">」
- URL: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script/type/importmap
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md / examples/generative-poster.md / examples/particle-product-hero.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md
- 備考: import map に integrity キーで ES モジュールの完全性を指定できる。ブラウザ対応は MDN の互換表で確認する（時点情報。2026-11-15 時点の互換表は未確認）

### S50 Sansec Forensics Team

> However, in February this year, a Chinese company bought the domain and the Github account. Since then, this domain was caught injecting malware on mobile devices via any site that embeds cdn.polyfill.io.

- 媒体・日付: Sansec「Polyfill supply chain attack hits 100K+ sites」2024-06-25
- URL: https://sansec.io/research/polyfill-supply-chain-attack
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / examples/shader-gradient-background.md
- 備考: CDN のドメインが買収され悪意のあるコードが配られた事例。外部 CDN を版固定だけでなく SRI やセルフホストで守る根拠

### S51 MDN

> If you have 1000 sprites to paint, try to do it as a single drawArrays() or drawElements() call.

- 媒体・日付: MDN「WebGL best practices」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / references/design-history.md
- 備考: 描画呼び出しをまとめる指針（draw call の数を減らす）。数値の上限は示されていない

### S52 MDN

> Handle webglcontextlost events, which can be emitted when the GPU runs out of memory, among other reasons. Offer different graphics quality settings, so the user can opt into lower quality when resources are constrained.

- 媒体・日付: MDN「WebGL best practices」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/shader-gradient-background.md
- 備考: GPU メモリ不足などで webglcontextlost が起きるので、品質設定を選べるようにする

### S53 MDN

> applications must be conscious of VRAM usage and not just allocate as much as possible.

- 媒体・日付: MDN「WebGL best practices」
- URL: https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/distortion-gallery.md
- 備考: VRAM の見積もりを意識する。上限を調べる移植可能な API は無いと同ページにある
