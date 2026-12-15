# 例: 図の配色を、ライトとダークで同じ読みに切り替える（図書館の貸出の推移）: コード断片

[dark-theme-series-colors.md](../dark-theme-series-colors.md) の「コード断片」の節を分けた。

外部のライブラリ・スクリプト・フォント・画像・計測は使わない。JavaScript も使わない（切り替えは CSS だけ）。色の値は CSS のカスタムプロパティに集め、ダークでは `@media (prefers-color-scheme: dark)` の中で値だけを差し替える。図の要素には、ライトの色を属性にも書いてあり、CSS が効かない環境でもライトで描ける。文書の外枠（`<meta name="viewport" content="width=device-width, initial-scale=1">` など）は省いた。

```html
<main>
<h1>夏の読書期間に伸びたのは児童書だけ（6 月 3.4 → 8 月 5.2 千冊）。ほかの 3 区分はほぼ横ばい</h1>
<figure>
<svg viewBox="0 0 340 290" role="img" font-size="13" font-family="system-ui, sans-serif" fill="#1d1d22"
     aria-label="区分別の月次貸出数（千冊）。4 月から 9 月。児童書は 6 月 3.4、7 月 4.6、8 月 5.2、9 月 3.6。一般書は 6.6 から 7.0 の間。雑誌は 2.2 から 2.4 の間。視聴覚は 1.6 から 1.7 の間">
  <rect class="band" x="124" y="56" width="72" height="200" fill="#eef1f6"/>
  <path class="grid" d="M34 206H214M34 156H214M34 106H214M34 56H214" stroke="#e1e3e8" stroke-width="1" fill="none"/>
  <path class="axis" d="M34 256H214" stroke="#8b909c" stroke-width="1.5" fill="none"/>
  <g class="tick" fill="#4a4a55">
    <text x="28" y="40" text-anchor="end">千冊</text>
    <text x="28" y="260.5" text-anchor="end">0</text><text x="28" y="210.5" text-anchor="end">2</text>
    <text x="28" y="160.5" text-anchor="end">4</text><text x="28" y="110.5" text-anchor="end">6</text>
    <text x="28" y="60.5" text-anchor="end">8</text>
    <text x="160" y="30" text-anchor="middle">7 月と 8 月</text>
    <text x="160" y="46" text-anchor="middle">（読書期間は 7/20〜8/31）</text>
    <text x="34" y="276" text-anchor="middle">4月</text><text x="70" y="276" text-anchor="middle">5月</text>
    <text x="106" y="276" text-anchor="middle">6月</text><text x="142" y="276" text-anchor="middle">7月</text>
    <text x="178" y="276" text-anchor="middle">8月</text><text x="214" y="276" text-anchor="middle">9月</text>
  </g>
  <polyline class="ln s1" points="34,178.5 70,176 106,171 142,141 178,126 214,166" fill="none" stroke="#c2410c" stroke-width="3.2" stroke-linejoin="round"/>
  <g class="mk s1" fill="#c2410c"><circle cx="34" cy="178.5" r="4"/><circle cx="70" cy="176" r="4"/><circle cx="106" cy="171" r="4"/><circle cx="142" cy="141" r="4"/><circle cx="178" cy="126" r="4"/><circle cx="214" cy="166" r="4"/></g>
  <polyline class="ln s2" points="34,86 70,91 106,83.5 142,81 178,88.5 214,86" fill="none" stroke="#1c3d7a" stroke-width="2" stroke-linejoin="round"/>
  <g class="mk s2" fill="#1c3d7a"><rect x="30.5" y="82.5" width="7" height="7"/><rect x="66.5" y="87.5" width="7" height="7"/><rect x="102.5" y="80" width="7" height="7"/><rect x="138.5" y="77.5" width="7" height="7"/><rect x="174.5" y="85" width="7" height="7"/><rect x="210.5" y="82.5" width="7" height="7"/></g>
  <polyline class="ln s3" points="34,196 70,198.5 106,196 142,201 178,201 214,198.5" fill="none" stroke="#27996d" stroke-width="2" stroke-linejoin="round" stroke-dasharray="7 4"/>
  <g class="mk s3" fill="#27996d"><path d="M34 191L38.5 199.5H29.5Z"/><path d="M70 193.5L74.5 202H65.5Z"/><path d="M106 191L110.5 199.5H101.5Z"/><path d="M142 196L146.5 204.5H137.5Z"/><path d="M178 196L182.5 204.5H173.5Z"/><path d="M214 193.5L218.5 202H209.5Z"/></g>
  <polyline class="ln s4" points="34,216 70,213.5 106,216 142,216 178,213.5 214,216" fill="none" stroke="#a2468a" stroke-width="2" stroke-linejoin="round" stroke-dasharray="1.5 4.5" stroke-linecap="round"/>
  <g class="mk s4" fill="#a2468a"><path d="M34 211L39 216L34 221L29 216Z"/><path d="M70 208.5L75 213.5L70 218.5L65 213.5Z"/><path d="M106 211L111 216L106 221L101 216Z"/><path d="M142 211L147 216L142 221L137 216Z"/><path d="M178 208.5L183 213.5L178 218.5L173 213.5Z"/><path d="M214 211L219 216L214 221L209 216Z"/></g>
  <g class="lab">
    <text x="228" y="170.5" font-weight="700">児童書 3.6</text>
    <text x="228" y="90.5">一般書 6.8</text>
    <text x="228" y="203">雑誌 2.3</text>
    <text x="228" y="220.5">視聴覚 1.6</text>
    <text x="178" y="114" text-anchor="middle" font-weight="700">5.2</text>
  </g>
</svg>
</figure>
<p class="note">線種と記号は、色が見えなくても区分を見分けるための手がかり。帯は 7 月と 8 月の 2 か月分で、点は月ごとの合計。読書期間と伸びの関係は、この図からは分からない</p>
<p class="note">出典: あおば市立図書館の貸出記録（架空）。期間: 4 月〜9 月。単位: 千冊（月ごとの合計）</p>
</main>
```

```css
:root {
  color-scheme: light dark; /* 既定の文字・背景・スクロールバーを、利用者の設定に合わせる */
  --bg: #ffffff; --text: #1d1d22; --muted: #4a4a55;
  --axis: #8b909c; --grid: #e1e3e8; --band: #eef1f6;
  --s1: #c2410c; --s2: #1c3d7a; --s3: #27996d; --s4: #a2468a; /* 児童書・一般書・雑誌・視聴覚 */
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #15181e; --text: #eceef3; --muted: #b9bfcb;
    --axis: #8b92a0; --grid: #2f3540; --band: #1e2430;
    --s1: #f0894a; --s2: #86a6f0; --s3: #58c995; --s4: #d27fb8;
  }
}
body { margin: 0; padding: 16px; background: var(--bg); color: var(--text); font: 16px/1.6 system-ui, sans-serif; }
main { max-width: 420px; margin: 0 auto; }
h1 { margin: 0 0 12px; font-size: 1.125rem; line-height: 1.5; }
figure { margin: 0; }
svg { display: block; width: 100%; height: auto; fill: var(--text); }
.band { fill: var(--band); }
.grid { stroke: var(--grid); }
.axis { stroke: var(--axis); }
.tick { fill: var(--muted); }
.s1 { --c: var(--s1); } .s2 { --c: var(--s2); } .s3 { --c: var(--s3); } .s4 { --c: var(--s4); }
.ln { stroke: var(--c); }
.mk { fill: var(--c); }
.note { margin: 8px 0 0; font-size: 0.875rem; color: var(--muted); }
```

新しい CSS の機能（`light-dark()` など）は使っていないので、`@supports` の分岐は持たない。`prefers-color-scheme` に対応しない環境は、`:root` の既定の値（ライト）のまま表示される（`@media` の中の値が当たらないだけ。S134 の対応状況は、取得時点で広く使える）。`color-scheme` に対応しない環境では、スクロールバーなどの既定の色が切り替わらないが、背景と文字の色は明示してあるので、図は読める（S135）。

### 計算の断片（Python）

この例の座標・コントラスト比・色の距離・色覚の違いの近似を再現する。標準ライブラリだけで動く。入力は、`../dark-theme-series-colors.md` の「仕様」の「色の値とコントラスト比」にある色の値（hex）とデータ値で、係数は S137（色覚の違いの行列）と S138（Oklab）の引用のとおり。ΔE は目安で、しきい値は持たない。

```python
import itertools, math

# データ（千冊）と図の座標。x = 34 + 36 * i、y = 256 - 25 * v（viewBox の単位）
SERIES = {
    "児童書": [3.1, 3.2, 3.4, 4.6, 5.2, 3.6],
    "一般書": [6.8, 6.6, 6.9, 7.0, 6.7, 6.8],
    "雑誌": [2.4, 2.3, 2.4, 2.2, 2.2, 2.3],
    "視聴覚": [1.6, 1.7, 1.6, 1.6, 1.7, 1.6],
}
COLORS = {
    "light": {"bg": "#ffffff", "text": "#1d1d22", "muted": "#4a4a55", "axis": "#8b909c",
              "grid": "#e1e3e8", "band": "#eef1f6",
              "児童書": "#c2410c", "一般書": "#1c3d7a", "雑誌": "#27996d", "視聴覚": "#a2468a"},
    "dark": {"bg": "#15181e", "text": "#eceef3", "muted": "#b9bfcb", "axis": "#8b92a0",
             "grid": "#2f3540", "band": "#1e2430",
             "児童書": "#f0894a", "一般書": "#86a6f0", "雑誌": "#58c995", "視聴覚": "#d27fb8"},
}
# S137 の Table 1、重度 1.0 の行（P 型・D 型）。線形 RGB の列ベクトルに左から掛ける
CVD = {
    "P": [[0.152286, 1.052583, -0.204868], [0.114503, 0.786281, 0.099216], [-0.003882, -0.048116, 1.051998]],
    "D": [[0.367322, 0.860646, -0.227968], [0.280085, 0.672501, 0.047413], [-0.011820, 0.042940, 0.968881]],
}
# S138 の linear_srgb_to_oklab の係数
M1 = [[0.4122214708, 0.5363325363, 0.0514459929],
      [0.2119034982, 0.6806995451, 0.1073969566],
      [0.0883024619, 0.2817188376, 0.6299787005]]
M2 = [[0.2104542553, 0.7936177850, -0.0040720468],
      [1.9779984951, -2.4285922050, 0.4505937099],
      [0.0259040371, 0.7827717662, -0.8086757660]]


def linear(hex_color):
    rgb = [int(hex_color[i:i + 2], 16) / 255 for i in (1, 3, 5)]
    return [c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4 for c in rgb]


def mul(m, v):
    return [sum(m[i][j] * v[j] for j in range(3)) for i in range(3)]


def luminance(hex_color):
    r, g, b = linear(hex_color)
    return 0.2126 * r + 0.7152 * g + 0.0722 * b


def ratio(a, b):  # WCAG のコントラスト比
    hi, lo = sorted((luminance(a), luminance(b)), reverse=True)
    return (hi + 0.05) / (lo + 0.05)


def oklab(lin):
    return mul(M2, [math.copysign(abs(x) ** (1 / 3), x) for x in mul(M1, lin)])


def distance(lin_a, lin_b):  # Oklab 内のユークリッド距離（ΔE。本 skill の目安）
    return math.dist(oklab(lin_a), oklab(lin_b))


def simulate(hex_color, kind):  # 行列を掛け、0〜1 に切り詰める
    return [min(1.0, max(0.0, x)) for x in mul(CVD[kind], linear(hex_color))]


def fmt(v):  # 表示用（末尾の .0 を落とす）
    s = f"{v:.1f}"
    return s[:-2] if s.endswith(".0") else s


print("y 座標（児童書）:", " ".join(f"{34 + 36 * i},{fmt(256 - 25 * v)}" for i, v in enumerate(SERIES["児童書"])))
for scheme, c in COLORS.items():
    print(f"[{scheme}] 背景に対する比")
    for name in ("text", "muted", "axis", "grid", "band", *SERIES):
        print(f"  {name:6} {ratio(c[name], c['bg']):6.2f}")
    print(f"  muted/band {ratio(c['muted'], c['band']):.2f}  text/band（5.2 の注記） {ratio(c['text'], c['band']):.2f}")
    print("  帯に対する系列色:", " ".join(f"{n} {ratio(c[n], c['band']):.2f}" for n in SERIES))
print("[系列間] 組 | 比 | ΔE | 色覚の違い（P 型・D 型の小さいほう）  ライト / ダーク")
for a, b in itertools.combinations(SERIES, 2):
    cells = []
    for scheme in ("light", "dark"):
        c = COLORS[scheme]
        cvd = min(distance(simulate(c[a], k), simulate(c[b], k)) for k in ("P", "D"))
        cells.append(f"{ratio(c[a], c[b]):.2f} {distance(linear(c[a]), linear(c[b])):.3f} {cvd:.3f}")
    print(f"  {a} - {b}: " + "  /  ".join(cells))
```

実行結果（`python3 -I` で実行して、上の座標の式、`../dark-theme-series-colors.md` の「仕様」の「色の値とコントラスト比」と「系列間の区別」の表と同じ値になることを確かめた。一致しない行は無かった）:

```text
y 座標（児童書）: 34,178.5 70,176 106,171 142,141 178,126 214,166
[light] 背景に対する比
  text    16.79
  muted    8.74
  axis     3.20
  grid     1.28
  band     1.13
  児童書      5.18
  一般書     10.51
  雑誌       3.58
  視聴覚      5.56
  muted/band 7.72  text/band（5.2 の注記） 14.83
  帯に対する系列色: 児童書 4.57 一般書 9.28 雑誌 3.16 視聴覚 4.91
[dark] 背景に対する比
  text    15.31
  muted    9.63
  axis     5.69
  grid     1.44
  band     1.14
  児童書      7.10
  一般書      7.39
  雑誌       8.64
  視聴覚      6.32
  muted/band 8.43  text/band（5.2 の注記） 13.40
  帯に対する系列色: 児童書 6.21 一般書 6.46 雑誌 7.56 視聴覚 5.53
[系列間] 組 | 比 | ΔE | 色覚の違い（P 型・D 型の小さいほう）  ライト / ダーク
  児童書 - 一般書: 2.03 0.322 0.215  /  1.04 0.249 0.227
  児童書 - 雑誌: 1.45 0.267 0.099  /  1.22 0.229 0.089
  児童書 - 視聴覚: 1.07 0.162 0.163  /  1.12 0.161 0.160
  一般書 - 雑誌: 2.93 0.296 0.290  /  1.17 0.194 0.155
  一般書 - 視聴覚: 1.89 0.232 0.104  /  1.17 0.146 0.085
  雑誌 - 視聴覚: 1.55 0.277 0.100  /  1.37 0.259 0.086
```
