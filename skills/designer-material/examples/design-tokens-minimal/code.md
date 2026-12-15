# 例: 最小のデザイントークン（DTCG 形式の JSON と CSS カスタムプロパティ）: コード断片

[design-tokens-minimal.md](../design-tokens-minimal.md) の「コード断片」の節を分けた。

JSON は S71 の最小例（`$value`・`$type`・エイリアス・寸法・色の形）と、S95（色のキー名・hex・成分の範囲）に沿う。構文は `python3 -m json.tool` で確認済みで、仕様への適合を検査するツールは通していない。

`reference.tokens.json`（色の値を持つ。成分は hex から 3 桁に丸めた値）:

```json
{
  "ref": {
    "color": {
      "$type": "color",
      "paper": { "$value": { "colorSpace": "srgb", "components": [1, 1, 1], "hex": "#ffffff" } },
      "mist": { "$value": { "colorSpace": "srgb", "components": [0.957, 0.961, 0.953], "hex": "#f4f5f3" } },
      "fog": { "$value": { "colorSpace": "srgb", "components": [0.706, 0.733, 0.71], "hex": "#b4bbb5" } },
      "ash": { "$value": { "colorSpace": "srgb", "components": [0.596, 0.627, 0.6], "hex": "#98a099" } },
      "stone": { "$value": { "colorSpace": "srgb", "components": [0.463, 0.494, 0.467], "hex": "#767e77" } },
      "slate": { "$value": { "colorSpace": "srgb", "components": [0.333, 0.361, 0.337], "hex": "#555c56" } },
      "ink": { "$value": { "colorSpace": "srgb", "components": [0.114, 0.133, 0.118], "hex": "#1d221e" } },
      "night": { "$value": { "colorSpace": "srgb", "components": [0.075, 0.086, 0.078], "hex": "#131614" } },
      "leaf-soft": { "$value": { "colorSpace": "srgb", "components": [0.663, 0.89, 0.784], "hex": "#a9e3c8" } },
      "leaf-light": { "$value": { "colorSpace": "srgb", "components": [0.498, 0.816, 0.671], "hex": "#7fd0ab" } },
      "leaf": { "$value": { "colorSpace": "srgb", "components": [0.106, 0.42, 0.31], "hex": "#1b6b4f" } },
      "leaf-deep": { "$value": { "colorSpace": "srgb", "components": [0.078, 0.322, 0.235], "hex": "#14523c" } },
      "rose-light": { "$value": { "colorSpace": "srgb", "components": [1, 0.616, 0.573], "hex": "#ff9d92" } },
      "rose": { "$value": { "colorSpace": "srgb", "components": [0.706, 0.137, 0.094], "hex": "#b42318" } }
    }
  }
}
```

`system.tokens.json`（ライトの役割と、値を直接持つ余白・角丸）:

```json
{
  "sys": {
    "color": {
      "$type": "color",
      "bg": { "$value": "{ref.color.paper}" },
      "surface": { "$value": "{ref.color.mist}" },
      "text": { "$value": "{ref.color.ink}" },
      "text-muted": { "$value": "{ref.color.slate}" },
      "border": { "$value": "{ref.color.stone}" },
      "accent": { "$value": "{ref.color.leaf}" },
      "accent-hover": { "$value": "{ref.color.leaf-deep}" },
      "on-accent": { "$value": "{ref.color.paper}" },
      "danger": { "$value": "{ref.color.rose}" },
      "on-danger": { "$value": "{ref.color.paper}" }
    },
    "space": {
      "$type": "dimension",
      "$description": "4px × 名前の数",
      "1": { "$value": { "value": 4, "unit": "px" } },
      "2": { "$value": { "value": 8, "unit": "px" } },
      "3": { "$value": { "value": 12, "unit": "px" } },
      "4": { "$value": { "value": 16, "unit": "px" } },
      "6": { "$value": { "value": 24, "unit": "px" } },
      "8": { "$value": { "value": 32, "unit": "px" } }
    },
    "radius": {
      "$type": "dimension",
      "sm": { "$value": { "value": 4, "unit": "px" } },
      "md": { "$value": { "value": 8, "unit": "px" } }
    }
  }
}
```

`system.dark.tokens.json`（同じ 10 役割への、別の割り当て。役割の名前は変えない）:

```json
{
  "sys": {
    "color": {
      "$type": "color",
      "bg": { "$value": "{ref.color.night}" },
      "surface": { "$value": "{ref.color.ink}" },
      "text": { "$value": "{ref.color.mist}" },
      "text-muted": { "$value": "{ref.color.fog}" },
      "border": { "$value": "{ref.color.ash}" },
      "accent": { "$value": "{ref.color.leaf-light}" },
      "accent-hover": { "$value": "{ref.color.leaf-soft}" },
      "on-accent": { "$value": "{ref.color.night}" },
      "danger": { "$value": "{ref.color.rose-light}" },
      "on-danger": { "$value": "{ref.color.night}" }
    }
  }
}
```

`tokens.css`（上の 3 つに対応する形。実案件では JSON から生成し、手で保守しない。外部のフォント・スクリプトは使わない）:

```css
:root {
  color-scheme: light dark;
  /* ref 層: 値を持つ。部品は参照しない */
  --hr-ref-color-paper: #ffffff;  --hr-ref-color-mist: #f4f5f3;  --hr-ref-color-fog: #b4bbb5;
  --hr-ref-color-ash: #98a099;    --hr-ref-color-stone: #767e77; --hr-ref-color-slate: #555c56;
  --hr-ref-color-ink: #1d221e;    --hr-ref-color-night: #131614;
  --hr-ref-color-leaf-soft: #a9e3c8; --hr-ref-color-leaf-light: #7fd0ab;
  --hr-ref-color-leaf: #1b6b4f;      --hr-ref-color-leaf-deep: #14523c;
  --hr-ref-color-rose-light: #ff9d92; --hr-ref-color-rose: #b42318;

  /* sys 層: ライトの割り当て */
  --hr-sys-color-bg: var(--hr-ref-color-paper);
  --hr-sys-color-surface: var(--hr-ref-color-mist);
  --hr-sys-color-text: var(--hr-ref-color-ink);
  --hr-sys-color-text-muted: var(--hr-ref-color-slate);
  --hr-sys-color-border: var(--hr-ref-color-stone);
  --hr-sys-color-accent: var(--hr-ref-color-leaf);
  --hr-sys-color-accent-hover: var(--hr-ref-color-leaf-deep);
  --hr-sys-color-on-accent: var(--hr-ref-color-paper);
  --hr-sys-color-danger: var(--hr-ref-color-rose);
  --hr-sys-color-on-danger: var(--hr-ref-color-paper);

  --hr-sys-space-1: 4px;  --hr-sys-space-2: 8px;  --hr-sys-space-3: 12px;
  --hr-sys-space-4: 16px; --hr-sys-space-6: 24px; --hr-sys-space-8: 32px;
  --hr-sys-radius-sm: 4px; --hr-sys-radius-md: 8px;
}

/* ダーク: 役割は同じ名前のまま、割り当てだけを差し替える */
@media (prefers-color-scheme: dark) {
  :root {
    --hr-sys-color-bg: var(--hr-ref-color-night);
    --hr-sys-color-surface: var(--hr-ref-color-ink);
    --hr-sys-color-text: var(--hr-ref-color-mist);
    --hr-sys-color-text-muted: var(--hr-ref-color-fog);
    --hr-sys-color-border: var(--hr-ref-color-ash);
    --hr-sys-color-accent: var(--hr-ref-color-leaf-light);
    --hr-sys-color-accent-hover: var(--hr-ref-color-leaf-soft);
    --hr-sys-color-on-accent: var(--hr-ref-color-night);
    --hr-sys-color-danger: var(--hr-ref-color-rose-light);
    --hr-sys-color-on-danger: var(--hr-ref-color-night);
  }
}

/* 使い方: 部品は sys だけを参照する。テーマごとの分岐を書かない */
body { background: var(--hr-sys-color-bg); color: var(--hr-sys-color-text); padding: var(--hr-sys-space-4); }
```

### oklch() と light-dark() で書く場合

上の `tokens.css` の末尾に足す。既定の hex と `@media` はそのまま残し、2 つの新しい書き方に対応するブラウザーだけが `@supports` の中で上書きする。`oklch()` の値は、14 色の hex から計算で変換した（明度は小数 3 桁、彩度は 4 桁、色相は 1 桁で丸めて、hex へ戻る）。

```css
/* 対応する環境だけが上書きする。条件は、使う 2 つの書き方の両方 */
@supports (color: light-dark(#000000, #ffffff)) and (color: oklch(0% 0 0)) {
  :root {
    /* ref 層: 値を oklch() で持つ（sRGB の範囲） */
    --hr-ref-color-paper: oklch(100% 0 0);
    --hr-ref-color-mist: oklch(96.9% 0.0028 128.5);
    --hr-ref-color-fog: oklch(78.5% 0.0114 149.8);
    --hr-ref-color-ash: oklch(69.7% 0.0136 149.2);
    --hr-ref-color-stone: oklch(58.4% 0.0142 149.1);
    --hr-ref-color-slate: oklch(46.7% 0.013 149.6);
    --hr-ref-color-ink: oklch(24.5% 0.0105 151.3);
    --hr-ref-color-night: oklch(19.6% 0.0061 156.6);
    --hr-ref-color-leaf-soft: oklch(86.9% 0.0702 164.5);
    --hr-ref-color-leaf-light: oklch(79.5% 0.0964 163.5);
    --hr-ref-color-leaf: oklch(47.3% 0.0885 165);
    --hr-ref-color-leaf-deep: oklch(39.3% 0.0727 165);
    --hr-ref-color-rose-light: oklch(79.3% 0.119 26.9);
    --hr-ref-color-rose: oklch(50% 0.1821 29.5);

    /* sys 層: ライトとダークを 1 行で書く（ライト, ダーク）。color-scheme は上で light dark を指定済み */
    --hr-sys-color-bg: light-dark(var(--hr-ref-color-paper), var(--hr-ref-color-night));
    --hr-sys-color-surface: light-dark(var(--hr-ref-color-mist), var(--hr-ref-color-ink));
    --hr-sys-color-text: light-dark(var(--hr-ref-color-ink), var(--hr-ref-color-mist));
    --hr-sys-color-text-muted: light-dark(var(--hr-ref-color-slate), var(--hr-ref-color-fog));
    --hr-sys-color-border: light-dark(var(--hr-ref-color-stone), var(--hr-ref-color-ash));
    --hr-sys-color-accent: light-dark(var(--hr-ref-color-leaf), var(--hr-ref-color-leaf-light));
    --hr-sys-color-accent-hover: light-dark(var(--hr-ref-color-leaf-deep), var(--hr-ref-color-leaf-soft));
    --hr-sys-color-on-accent: light-dark(var(--hr-ref-color-paper), var(--hr-ref-color-night));
    --hr-sys-color-danger: light-dark(var(--hr-ref-color-rose), var(--hr-ref-color-rose-light));
    --hr-sys-color-on-danger: light-dark(var(--hr-ref-color-paper), var(--hr-ref-color-night));
  }
}
```

DTCG の JSON で `oklch` の値を持つ場合の形（3 色だけ示す。残りの 11 色も同じ形）。成分は [明度, 彩度, 色相] の順で、明度は 0〜1。`hex` は 6 桁の fallback で、上の `tokens.css` の hex と同じ値にした。

```json
{
  "ref": {
    "color": {
      "$type": "color",
      "ink": { "$value": { "colorSpace": "oklch", "components": [0.245, 0.0105, 151.3], "hex": "#1d221e" } },
      "leaf": { "$value": { "colorSpace": "oklch", "components": [0.473, 0.0885, 165], "hex": "#1b6b4f" } },
      "rose": { "$value": { "colorSpace": "oklch", "components": [0.5, 0.1821, 29.5], "hex": "#b42318" } }
    }
  }
}
```

### oklch() の値を hex から再現する（Python）

上の 14 個の `oklch()` と、DTCG の JSON の `components` を作った変換を、標準ライブラリだけで再現する。入力は 14 色の hex、出力は `oklch()` の値、丸めた値から hex へ戻した結果の一致判定、DTCG の `components`（[明度, 彩度, 色相]）。色を変えたら、hex だけを直して実行し、出力を CSS と JSON に貼る（手で換算しない）。

- 変換の係数は、Oklab の開発者の解説にあるコード（S103）の 2 組の行列（線形 sRGB から Oklab へ、Oklab から線形 sRGB へ）と、立方根・3 乗の手順に一致する
- OKLCH は Oklab の極座標表現で、C は √(a² + b²)、h は atan2(b, a)（S103）
- sRGB の値と線形の値の変換（0.04045・12.92・2.4・0.0031308）は、S103 に無い（同ページは前の記事を指す）。標準の式を使い、本 skill の記述として扱う
- 丸めの桁は、本例の `oklch()` と同じ（明度は小数 3 桁、彩度は 4 桁、色相は 1 桁）。彩度が 0.0005 未満の色は無彩色として、彩度と色相を 0 にする（本 skill の目安）

```python
import math

HEX = {
    "paper": "#ffffff", "mist": "#f4f5f3", "fog": "#b4bbb5", "ash": "#98a099",
    "stone": "#767e77", "slate": "#555c56", "ink": "#1d221e", "night": "#131614",
    "leaf-soft": "#a9e3c8", "leaf-light": "#7fd0ab", "leaf": "#1b6b4f",
    "leaf-deep": "#14523c", "rose-light": "#ff9d92", "rose": "#b42318",
}

def to_linear(v8):
    c = v8 / 255
    return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4

def from_linear(x):
    x = min(1.0, max(0.0, x))
    return 12.92 * x if x <= 0.0031308 else 1.055 * x ** (1 / 2.4) - 0.055

def hex_to_oklch(h):
    r, g, b = (to_linear(int(h[i:i + 2], 16)) for i in (1, 3, 5))
    l = 0.4122214708 * r + 0.5363325363 * g + 0.0514459929 * b
    m = 0.2119034982 * r + 0.6806995451 * g + 0.1073969566 * b
    s = 0.0883024619 * r + 0.2817188376 * g + 0.6299787005 * b
    l_, m_, s_ = (math.copysign(abs(v) ** (1 / 3), v) for v in (l, m, s))
    L = 0.2104542553 * l_ + 0.7936177850 * m_ - 0.0040720468 * s_
    a = 1.9779984951 * l_ - 2.4285922050 * m_ + 0.4505937099 * s_
    bb = 0.0259040371 * l_ + 0.7827717662 * m_ - 0.8086757660 * s_
    return L, math.hypot(a, bb), math.degrees(math.atan2(bb, a)) % 360

def oklch_to_hex(L, C, H):
    a = C * math.cos(math.radians(H))
    b = C * math.sin(math.radians(H))
    l_ = L + 0.3963377774 * a + 0.2158037573 * b
    m_ = L - 0.1055613458 * a - 0.0638541728 * b
    s_ = L - 0.0894841775 * a - 1.2914855480 * b
    l, m, s = l_ ** 3, m_ ** 3, s_ ** 3
    rgb = (
        +4.0767416621 * l - 3.3077115913 * m + 0.2309699292 * s,
        -1.2684380046 * l + 2.6097574011 * m - 0.3413193965 * s,
        -0.0041960863 * l - 0.7034186147 * m + 1.7076147010 * s,
    )
    return "#" + "".join(f"{round(from_linear(v) * 255):02x}" for v in rgb)

mismatch = 0
for name, hx in HEX.items():
    L, C, H = hex_to_oklch(hx)
    Lr, Cr, Hr = round(L, 3), round(C, 4), round(H, 1)
    if C < 0.0005:
        Cr, Hr = 0, 0
    back = oklch_to_hex(Lr, Cr, Hr)
    ok = back == hx
    mismatch += not ok
    css = f"oklch({round(Lr * 100, 1):g}% {Cr:g} {Hr:g})"
    print(f"--hr-ref-color-{name}: {css};  /* {hx} -> {back} {'一致' if ok else '不一致'} */")
    print(f'  "{name}": components [{Lr:g}, {Cr:g}, {Hr:g}]')
raise SystemExit(1 if mismatch else 0)
```

### 確認用の HTML

トークンを使う側の最小の画面。色は `--hr-sys-*` だけを参照し、テーマの分岐を書かない。`tokens.css` は上の 2 つの CSS を 1 ファイルにしたもの。静的で、操作を持たない（ボタンは見た目の確認用）。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>請求書 No.0042 | ハリマ帳</title>
<link rel="stylesheet" href="tokens.css">
<style>
  .card { max-width: 32rem; margin: 0 auto; padding: var(--hr-sys-space-4); background: var(--hr-sys-color-bg); border: 1px solid var(--hr-sys-color-border); border-radius: var(--hr-sys-radius-md); line-height: 1.7; }
  h1 { margin: 0 0 var(--hr-sys-space-2); font-size: 1.25rem; }
  .muted { margin: 0 0 var(--hr-sys-space-4); color: var(--hr-sys-color-text-muted); }
  .error { color: var(--hr-sys-color-danger); }
  .nw { white-space: nowrap; }
  label { display: block; margin: var(--hr-sys-space-4) 0; }
  input { display: block; box-sizing: border-box; width: 100%; margin-top: var(--hr-sys-space-1); padding: var(--hr-sys-space-2) var(--hr-sys-space-3); font: inherit; color: var(--hr-sys-color-text); background: var(--hr-sys-color-surface); border: 1px solid var(--hr-sys-color-border); border-radius: var(--hr-sys-radius-sm); }
  a { color: var(--hr-sys-color-accent); }
  .btn { padding: var(--hr-sys-space-3) var(--hr-sys-space-4); font: inherit; color: var(--hr-sys-color-on-accent); background: var(--hr-sys-color-accent); border: 0; border-radius: var(--hr-sys-radius-sm); }
</style>
</head>
<body>
<main class="card">
  <h1>請求書 No.0042</h1>
  <p class="muted">カワセ計器 宛て・支払期限 <span class="nw">12 月 25 日</span></p>
  <p>金額は 128,000 円。入金はまだ確認できていません。</p>
  <p class="error">支払期限を過ぎています。</p>
  <label>メモ<input value="電話で確認する" readonly></label>
  <p><a href="#history">取引先の履歴を見る</a></p>
  <button class="btn" type="button">督促を送る</button>
</main>
</body>
</html>
```
