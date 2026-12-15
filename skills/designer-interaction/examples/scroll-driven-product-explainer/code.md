# 例: スクロールで進む製品紹介（scroll-driven animations・静的な最終状態）: コード断片

[scroll-driven-product-explainer.md](../scroll-driven-product-explainer.md) の「コード断片」の節を分けた。

図と説明は同じ区画（`.story`）に置く。既定のスタイルは「分解した状態で静止・固定なし」で、動きは機能検出と動きの設定が揃ったときだけ足す。外部のライブラリ・フォント・画像ファイル・計測は使わない。

```html
<main class="page">
  <h1>ホタル</h1>
  <p class="lead">前を照らし、後ろから見つけてもらう自転車ライト。</p>

  <section aria-labelledby="story-title">
    <h2 id="story-title">4 つの部品でできている</h2>
    <div class="story">
    <div class="stage">
      <svg viewBox="0 0 360 400" role="img" aria-labelledby="fig-title">
        <title id="fig-title">自転車ライト「ホタル」の分解図。上から、レンズ・LED 基板・電池・ケース</title>
        <g class="layer" style="--dy:-100px">
          <rect class="part lens" x="80" y="140" width="160" height="40" rx="14"/>
          <circle class="badge" cx="48" cy="160" r="12"/><text class="badge-t" x="48" y="166" text-anchor="middle">1</text>
          <text class="lab" x="256" y="166">レンズ</text>
        </g>
        <g class="layer" style="--dy:-45px">
          <rect class="part" x="80" y="180" width="160" height="12" rx="3"/>
          <circle class="dot" cx="120" cy="186" r="3"/><circle class="dot" cx="160" cy="186" r="3"/><circle class="dot" cx="200" cy="186" r="3"/>
          <circle class="badge" cx="48" cy="186" r="12"/><text class="badge-t" x="48" y="192" text-anchor="middle">2</text>
          <text class="lab" x="256" y="192">LED 基板</text>
        </g>
        <g class="layer" style="--dy:10px">
          <rect class="part" x="88" y="192" width="144" height="44" rx="8"/>
          <circle class="badge" cx="48" cy="214" r="12"/><text class="badge-t" x="48" y="220" text-anchor="middle">3</text>
          <text class="lab" x="256" y="220">電池</text>
        </g>
        <g class="layer" style="--dy:65px">
          <path class="part" d="M72 236 h176 v24 a14 14 0 0 1 -14 14 h-148 a14 14 0 0 1 -14 -14 z"/>
          <circle class="badge" cx="48" cy="258" r="12"/><text class="badge-t" x="48" y="264" text-anchor="middle">4</text>
          <text class="lab" x="256" y="264">ケース</text>
        </g>
      </svg>
    </div>
    <ol class="steps">
      <li class="step"><p><strong>1 レンズ</strong> <span class="ph">光を前へまとめ、</span><span class="ph">横からも見えるように広げる。</span></p></li>
      <li class="step"><p><strong>2 LED 基板</strong> <span class="ph">白色の LED が 3 つ。</span><span class="ph">明るさは 3 段階で切り替える。</span></p></li>
      <li class="step"><p><strong>3 電池</strong> <span class="ph">USB で充電する。</span><span class="ph">外して充電もできる。</span></p></li>
      <li class="step"><p><strong>4 ケース</strong> <span class="ph">ハンドルに、</span><span class="ph">工具なしで留める。</span></p></li>
    </ol>
    </div>
  </section>
</main>
```

```css
:root {
  color-scheme: light dark;
  --bg: #f1eafb; --surface: #e8dff4; --text: #261a33; --text-2: #4e4259; --accent: #7b2fc4; --on-accent: #ffffff; --line: #766a84; --part: #ddd2ec;
}
@media (prefers-color-scheme: dark) {
  :root { --bg: #1a1422; --surface: #241c2f; --text: #f3eef8; --text-2: #c0b5cc; --accent: #d69af8; --on-accent: #1a1422; --line: #9a8da8; --part: #33293f; }
}
body { margin: 0; background: var(--bg); color: var(--text);
  font-family: system-ui, -apple-system, "Hiragino Sans", "Yu Gothic UI", "Noto Sans CJK JP", sans-serif; line-height: 1.7; }
.page { max-width: 960px; margin: 0 auto; padding: 32px 16px 64px; }
h1 { font-size: 40px; line-height: 48px; margin: 0 0 8px; }
h2 { font-size: 24px; line-height: 32px; margin: 0 0 16px; }
.lead { margin: 0 0 32px; color: var(--text-2); font-size: 18px; }

/* 既定: 分解した状態で静止。固定も動きも無い（縮小版・非対応のブラウザーはここまで）*/
.stage { margin: 0 auto 16px; }
.stage svg { display: block; width: 100%; max-width: 440px; height: auto; margin: 0 auto; }
.ph { display: inline-block; }                         /* 句の途中で折り返さない（語中の改行と、行頭の「る。」を避ける）*/
.layer { transform: translateY(var(--dy)); }
.part { fill: var(--part); stroke: var(--line); stroke-width: 2; }
.lens { fill-opacity: 0.7; }
.dot { fill: var(--accent); }
.badge { fill: var(--accent); }
.badge-t { fill: var(--on-accent); font-size: 16px; font-weight: 700; }
.lab { fill: var(--text); font-size: 18px; }
.steps { list-style: none; margin: 0; padding: 0; display: grid; gap: 12px; }
.step { box-sizing: border-box; padding: 4px 16px; border: 1px solid var(--line); border-radius: 8px; }
.step p { margin: 8px 0; }

/* 動き: 機能検出と動きの設定が揃ったときだけ足す。狭く、かつ高さが 36em 未満の画面（文字を大きくした狭い画面など）は、固定しない静止版のまま */
@keyframes explode { from { transform: none; } to { transform: translateY(var(--dy)); } }
@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    @media (min-width: 720px), (min-height: 36em) {      /* em は、ブラウザーの文字サイズの設定で変わる。舞台が画面の半分を占め続けるので、文字が大きいと、説明を読む下の半分が狭くなる */
      .page { padding-bottom: 0; }                         /* 区画の下端でページを終える（最後の説明が舞台の下に隠れない）*/
      .story { height: 250vh; view-timeline-name: --story; view-timeline-axis: block; view-timeline-inset: 0px; }   /* auto だと scroll-padding を足し込み、範囲がずれる */
      .stage { position: sticky; top: 0; z-index: 1; height: 50vh; margin: 0 auto; display: grid; place-items: center; background: var(--bg); }
      .stage svg { max-height: 100%; }
      .steps { gap: 0; }
      .step { min-height: 50vh; display: flex; align-items: flex-start; padding-top: 16px; border: 0; }   /* 説明を舞台の直下に寄せる */
      .layer { animation: explode linear both; animation-timeline: --story; animation-range: cover 28.571% cover 71.429%; }
      @media (max-width: 719.98px) {
        html { scroll-padding-top: 50vh; }                 /* 狭い画面だけ。PageDown・Space の送り量から、固定した舞台（50vh）の分を引く */
      }
      @media (min-width: 720px) {
        .story { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); column-gap: 32px; align-items: start; }
        .stage { grid-column: 1; height: 100vh; }
        .steps { grid-column: 2; }
        .step { min-height: 62.5vh; align-items: center; padding-top: 4px; }
      }
    }
  }
}
```

スクリプトは使わない。この例は計測を入れない。本番で計測を足す場合は、動きの設定を尊重する。

### ライブラリを使う場合

スクロール連動のライブラリ（GSAP のスクロール連動の機能など）を使うのが現場で一般的な場面がある。この例の本体は、ライブラリ無しで動く（上のコード）。足すなら、次の 3 点を守る。

- 版を固定する。実装する時点で確認した版の番号を、依存の記述に書く（本 skill の台帳に版の番号は無い）。`@latest` のような浮動タグは使わない
- 外部の配信元から読むなら、Subresource Integrity（`integrity` と `crossorigin`）を必須とする。可能なら自前で配信する。実行時に外部 URL を動的に `import()` する書き方は禁止する
- 本体の姿は変えない。ライブラリは、非対応のブラウザーに同じ動きを足すときだけに限る。従来のスクロールイベントによる実装は、メインスレッドで処理され、スクロールと動きの同期が難しい（S146）。動きを減らす設定では、ライブラリの動きも止める
