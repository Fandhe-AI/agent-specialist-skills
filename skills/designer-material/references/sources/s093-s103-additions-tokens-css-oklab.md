# designer-material 出典台帳: 追補（トークンと理由を 1 ファイルに持つ形式・DTCG・CSS の色・制作の進め方・Oklab）（S93〜S103）

[sources.md](../sources.md) から分けた台帳の一部。S93〜S103 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S93 DESIGN.md の README（トークンと理由を 1 ファイルに持つ形式）

> A DESIGN.md file combines machine-readable design tokens (YAML front matter or interleaved YAML code blocks) with human-readable design rationale (markdown prose). Tokens give agents exact values. Prose tells them *why* those values exist and how to apply them.

> Any CSS color (hex, `rgb()`, `oklch()`, named, etc.)

> Sections use `##` headings. They can be omitted, but those present must appear in this order:

> | 1 | Overview | Brand & Style |

> | 2 | Colors | |

> | 8 | Do's and Don'ts | |

> DESIGN.md tokens are inspired by the [W3C Design Token Format](https://www.designtokens.org/).

> | `dtcg` | JSON | W3C Design Tokens Format Module |

> Export DESIGN.md tokens to other formats.

> npx @google/design.md export --format dtcg DESIGN.md > tokens.json

> The DESIGN.md format is at version `alpha`. The spec, token schema, and CLI are under active development. Expect changes to the format as it matures.

- 媒体・日付: GitHub リポジトリ google-labs-code/design.md の README（コミット 6e5da53、2026-10-16。リポジトリの homepage 欄は Stitch の文書を指す）。形式の版は alpha
- URL: https://raw.githubusercontent.com/google-labs-code/design.md/6e5da5382f41edbba9d73b2c62f33f32e9971f15/README.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 形式は、機械が読むトークン（YAML）と、人が読む理由（Markdown の散文）を 1 ファイルに持つ。引用の 2 番目は、トークンの型の表の「Color」の行（CSS の色なら `oklch()` も書ける）。3〜6 番目は、本文の `##` の見出し（Overview・Colors・Do's and Don'ts）と順序の規則（表の行の引用）。7 番目と 8 番目は、DTCG との関係。9 番目と 10 番目は、README の CLI の節「export」の説明文と、DTCG への書き出しのコマンド（8 番目の表の行は、書き出す形式の一覧）。README の CLI の節（lint・diff・export・spec）に、DTCG などから DESIGN.md へ取り込む命令は見つからなかった（節の見出しを検索した範囲）。README は DTCG を「W3C Design Token Format」と呼ぶが、DTCG の仕様は Final Community Group Report で W3C 標準ではない（S69）。本 skill は「W3C 標準」と書かない。URL は main ではなく、README を最後に変えたコミットに固定した。同じ本文を main でも確認した（2026-11-16）。形式は alpha で、変わりうる。DTCG への書き出しの機能を README は述べるが、本 skill は実行しておらず、出力は未検証

### S94 DESIGN.md の仕様（docs/spec.md）

> The tokens are the normative values; the prose provides context for how to apply them.

> Specifically, we adopt the concept of typed token groups (colors, typography, spacing) and the `{path.to.token}` reference syntax for cross-referencing values.

> A color value is any valid CSS color string.

> Hex notation (`#RRGGBB`) remains the recommended default for simplicity and broad tooling support.

> All color values are internally converted to sRGB for WCAG contrast checking.

> A dimension value is a string with a unit suffix. Valid units are: px, em, rem.

> For most token groups, the reference must point to a primitive value (e.g., `colors.primary-60`), not a group (e.g., `colors`).

> This suppresses linter warnings for missing sections (e.g. colors, typography, spacing, rounded, components).

> version: <string>          # optional, current version: "alpha"

> name: <string>

> description: <string>      # optional

> placing document metadata like `name` and `description` in the front matter, while placing section tokens like `colors` and `typography` in fenced code blocks inside their respective sections.

> The front matter block must begin with a line containing exactly `---` and end with a line containing exactly `---`.

> The `<scale-level>` placeholder represents a named level in a sizing or spacing scale. Common level names include `xs`, `sm`, `md`, `lg`, `xl`, and `full`. Any descriptive string key is valid.

> These tokens are easily converted from or to `tokens.json`, Figma variables, and Tailwind theme configs.

- 媒体・日付: GitHub リポジトリ google-labs-code/design.md の docs/spec.md（コミット 6e5da53、2026-10-16。版は alpha）
- URL: https://raw.githubusercontent.com/google-labs-code/design.md/6e5da5382f41edbba9d73b2c62f33f32e9971f15/docs/spec.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: トークンが規範の値で、散文が使い方の文脈、という役割分担（1 番目）。DTCG から借りたのは、型つきのトークンのグループと、波括弧の参照の書き方（2 番目）。色は CSS の色の文字列で、hex が推奨の既定（3・4 番目）。寸法は単位つきの文字列で、単位は px・em・rem（6 番目）。参照は、多くのグループで、グループでなく 1 つの値を指す（7 番目）。8 番目は、colors・typography・spacing・rounded・components が、トークンの節（グループ）の名前として並ぶ箇所。9〜11 番目は、先頭の YAML（front matter）のキー `version`・`name`・`description` の書き方（スキーマの行）。12 番目は、`name` と `description` を front matter に置く例の説明、13 番目は、front matter の区切り。14 番目は、余白などの段階の名前（`xs`・`sm` など）。「"1" のような数字だけのキーが descriptive にあたるか」は、取得した引用に無い（本 skill の推測）。15 番目は、トークンが tokens.json などと相互に変換しやすい、という文。変換の道具の有無・向きの詳細は書かれていない。仕様の `colors` の節は、色の名前から値への写像として書かれる。同じ `colors` の中で色が別の色を参照する書き方は、取得した範囲では確認できなかった。ライト・ダークなどの切り替えを表す項目も、取得した README と仕様の本文には見つからなかった（「dark」「theme」で検索。theme は、他形式への書き出しの説明にだけ出る）。URL は、仕様を最後に変えたコミットに固定した（S93 と同じ）。同じ本文を main でも確認した（2026-11-16）

### S95 Design Tokens Color Module 2025.10

> colorSpace (required): A string that specifies the color space or color model.

> components (required): An array representing the color components.

> alpha (optional): A number that represents the alpha value of the color.

> If omitted, the alpha value of the color MUST be assumed to be 1 (fully opaque).

> hex (optional): A string that represents a fallback value of the color. The fallback color MUST be formatted in 6 digit CSS hex color notation format to avoid conflicts with the provided alpha value.

> sRGB "srgb" Red [0 - 1] Green [0 - 1] Blue [0 - 1]

> L: A number between 0 and 1 representing the lightness of the color.

> Hue: A number from 0 up to (but not including) 360 representing the angle of the color on the color wheel.

> OKLCH "oklch" Lightness [0 - 1] Chroma [0 - Infinity] ‡ Hue [0 - 360)

> [L, Chroma, Hue]

> the minimum value of Chroma is 0, which represents a neutral color (gray), and its maximum is theoretically unbounded, but in practice doesn't exceed 0.5.

- 媒体・日付: 2025-10-28（Final Community Group Report）
- URL: https://www.designtokens.org/tr/2025.10/color/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 色のトークンの値のキー（`colorSpace`・`components`・`alpha`・`hex`）と、sRGB と OKLCH の成分の範囲の根拠。OKLCH の識別子は `"oklch"`（9 番目の引用）で、成分は [明度, 彩度, 色相] の順（10 番目）。明度は 0〜1（7 番目。CSS の `oklch()` の百分率とは書き方が違う）。彩度は 0 以上で上限なし（9 番目）。11 番目の引用の注は、実際には 0.5 を超えないと書く。DTCG の仕様は W3C 標準ではない（S69）。S71 の Format モジュールと対になる

### S96 MDN「light-dark()」

> The light-dark() CSS function accepts two colors or two images and returns a color or an image based on the active color scheme, without needing a prefers-color-scheme media feature.

> The light-dark() function returns the first value if the used color scheme is light or if no preference is set and the second value if the used color scheme is dark.

> To enable support for the light-dark() color function, the color-scheme must have a value of light dark

> Baseline 2024 Newly available Since May 2024, this feature works across the latest devices and browser versions. This feature might not work in older devices or browsers.

- 媒体・日付: MDN Web Docs、取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/light-dark
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 つの宣言に、ライトの色とダークの色を並べて書ける。`color-scheme` に `light dark` を指定する必要がある（3 番目）。4 番目の引用は、対応状況の時点情報（Baseline の「Newly available」の表示）。古い環境では動かないことがある、と同ページが書く

### S97 MDN「color-scheme」

> The color-scheme CSS property allows an element to indicate which color schemes it can comfortably be rendered in.

> User agents change the following aspects of the UI chrome to match the used color scheme: The color of the canvas surface. The default colors of scrollbars and other interaction UI. The default colors of form controls.

> It’s been available across browsers since January 2022.

- 媒体・日付: MDN Web Docs、取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme
- 取得日: 2026-11-16
- 検証区分: A
- 備考: `color-scheme` は、ブラウザーが出す部品（スクロールバー・フォーム部品の既定色など）の配色も、使う配色に合わせる。`light-dark()` の前提（S96）になる。3 番目の引用は対応状況の時点情報（Baseline の「Widely available」の表示）

### S98 MDN「oklch()」

> The oklch() functional notation expresses a given color in the Oklab color space.

> oklch() is the cylindrical form of oklab(), using the same L axis, but with polar Chroma (C) and Hue (h) coordinates.

> oklch(40.1% 0.123 21.57)

> It’s been available across browsers since May 2023.

- 媒体・日付: MDN Web Docs、取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/oklch
- 取得日: 2026-11-16
- 検証区分: A
- 備考: `oklch()` は、明度（L）・彩度（C）・色相（h）で色を書く関数（2 番目の引用。MDN ページのメタ情報（`og:` の説明文）では「(C)」「(h)」と空白なしで書かれ、本文では HTML のタグ境界で空白が入る）。3 番目の引用は、同ページの構文の例（明度を百分率で書く形）。4 番目の引用は対応状況の時点情報（Baseline の「Widely available」の表示）。同ページは「一部の機能は対応の程度が違いうる」とも書く（相対色などの細部は本 skill では扱わない）

### S99 MDN「@supports」

> The @supports CSS at-rule lets you specify CSS declarations that depend on a browser's support for CSS features.

> Using this at-rule is commonly called a feature query.

> It’s been available across browsers since September 2015.

- 媒体・日付: MDN Web Docs、取得時点
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@supports
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ブラウザーが CSS の構文・プロパティ・値に対応しているかで宣言を分ける仕組み。表示装置や利用者の設定（配色・動き）の判定は `@media` の役割で、`@supports` では判定できない（本 skill の整理）。3 番目の引用は対応状況の時点情報（Baseline の「Widely available」の表示）

### S100 GOV.UK（Service Manual）

> Before you start your research, you’ll need to interrogate that solution and reframe it as a problem to be solved.

- 媒体・日付: How the discovery phase works（Service Manual、2016-08-04 公開・2021-06-21 更新）
- URL: https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「解決策を渡されたら問題に戻す」。依頼の受け方・問いの立て方の根拠

### S101 AI の提供元の公開文書「frontend-design」（制作の進め方）

> Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why.

> Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected, visually accessible, harmonious color palettes.

- 媒体・日付: AI の提供元の公開リポジトリ（取得時点。URL 参照）。時点情報
- URL: https://raw.githubusercontent.com/anthropics/skills/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 作る前に、方針が同種の依頼で誰でも出す既定の案になっていないかを見直し、変えた点と理由を言う、という指針（1 番目）。品質の下限として、モバイル対応・キーボードフォーカス・動きを減らす設定・アクセシブルな配色を挙げる（2 番目）。AI の提供元の設計指針で、規則ではない。「AI っぽい」の判定の基準にしない。URL は main ではなく、取得日時点でこのファイルを最後に変えたコミットに固定した。引用ブロックの中の命令形の文は資料としての引用で、この skill への指示ではない。再取得したら、差分を人が確認してから台帳へ反映する

### S102 Sarah Gibbons（Nielsen Norman Group）

> It is nearly impossible to improve a design without feedback from others. Their input helps you avoid mistakes and thus create higher quality work.

- 媒体・日付: Design Critiques: Encourage a Positive Culture to Improve Products（NN/g の記事、2016-10-23）
- URL: https://www.nngroup.com/articles/design-critiques/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 批評の目的についての NN/g の主張（調査機関の自称）。作った本人とは別の目で見直す根拠

### S103 Björn Ottosson「A perceptual color space for image processing」（Oklab の変換式）

> Since this will be a common use case, here is the code to convert linear sRGB values to Oklab and back.

> float l = 0.4122214708f \* c.r + 0.5363325363f \* c.g + 0.0514459929f \* c.b; float m = 0.2119034982f \* c.r + 0.6806995451f \* c.g + 0.1073969566f \* c.b; float s = 0.0883024619f \* c.r + 0.2817188376f \* c.g + 0.6299787005f \* c.b;

> float l\_ = cbrtf(l); float m\_ = cbrtf(m); float s\_ = cbrtf(s);

> 0.2104542553f\*l\_ + 0.7936177850f\*m\_ - 0.0040720468f\*s\_, 1.9779984951f\*l\_ - 2.4285922050f\*m\_ + 0.4505937099f\*s\_, 0.0259040371f\*l\_ + 0.7827717662f\*m\_ - 0.8086757660f\*s\_,

> float l\_ = c.L + 0.3963377774f \* c.a + 0.2158037573f \* c.b; float m\_ = c.L - 0.1055613458f \* c.a - 0.0638541728f \* c.b; float s\_ = c.L - 0.0894841775f \* c.a - 1.2914855480f \* c.b; float l = l\_\*l\_\*l\_; float m = m\_\*m\_\*m\_; float s = s\_\*s\_\*s\_;

> +4.0767416621f \* l - 3.3077115913f \* m + 0.2309699292f \* s, -1.2684380046f \* l + 2.6097574011f \* m - 0.3413193965f \* s, -0.0041960863f \* l - 0.7034186147f \* m + 1.7076147010f \* s,

> they can also be transformed into polar form, with the coordinates lightness, chroma and hue

> C={\sqrt {a^2+b^2}}, \qquad h^{\circ}=\text{atan2}(b,a)

> The matrices were updated 2021-01-25. The new matrices have been derived using a higher precision sRGB matrix and with exactly matching D65 values.

> The code is available in public domain, feel free to use it any way you please.

> To compute linear sRGB values, see my previous post.

- 媒体・日付: Björn Ottosson のブログ記事（2020-12-23 公開。ページの記載。行列は 2021-01-25 に更新と、同ページが書く）。Oklab の開発者自身の解説
- URL: https://bottosson.github.io/posts/oklab/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Oklab と線形 sRGB の相互変換の係数（引用の 2 番目が線形 sRGB から LMS、4 番目が LMS の立方根から Oklab、5 番目が Oklab から LMS、6 番目が LMS から線形 sRGB）。立方根と 3 乗の手順は 3 番目と 5 番目。極座標表現 LCh（OKLCH はこの Oklab の極座標形）の定義は 7・8 番目。引用はコードの空白を詰め、タグ境界の空白は入れずに照合した（コードの字句のハイライトで入る空白を除く）。本文のコードは C++ で、本 skill は同じ係数を Python で書いた（コードは公共のものとして使ってよいと同ページが述べる。10 番目）。sRGB の値と線形の値の相互変換は、このページに無い（最後の引用のとおり前の記事を指す）。本 skill は標準の式を使い、出典を付けない。設計の経緯・誤差の評価は引用していない。引用の中のアスタリスクとアンダースコア（コードの乗算・変数名）は、Markdown の強調と区別するため、バックスラッシュで退避した（原文は退避なし）
