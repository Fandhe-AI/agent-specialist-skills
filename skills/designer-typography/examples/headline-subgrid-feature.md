# 例: 特集ページの見せ場（特大の見出し 1 点と subgrid の構図）

読み物サイトの特集ページの冒頭を、特大の見出し 1 点と、記事 3 本の案内の並びで組む例。声を出すのは見出し 1 点だけにし、記事の案内は `subgrid` で行の高さを共有して、題の行数が違っても要旨と書き手の行をそろえる。`subgrid` に対応しない環境での姿も示す。題材は架空の文芸誌と記事で、実在のメディア・人物・作品は含まない。Web で見せ場を作るとき、文字の大きさと並びの設計に入る前に開く。

## 依頼

- 媒体: 架空の文芸誌「灯台通信」のウェブ版、第 7 号の特集ページの冒頭（最初の画面と、記事 3 本の案内）
- 依頼文（架空）: 「特集ページの最初の画面を見せ場にしたい。題は大きく見せたいが、読みにくくはしたくない。記事の案内は 3 本を並べたい」
- 想定する読み手: 寝る前にスマートフォンで開く人と、デスクトップで読む人。日本語の読み手で、文字サイズを変えている人もいる（想定）
- 範囲外: 記事本文の組み、写真・イラスト、動き・遷移（導入されていれば designer-interaction）、サイト全体の見た目の方向性（導入されていれば designer-web）

### 根拠の範囲（先に読む）

- 出典のある事実: 入れ子のグリッドは、親のトラックと独立しているので、入れ子の項目を親の線にそろえにくい。`subgrid` を指定すると、入れ子のグリッドが親のトラックを使う（S73）。行のトラックが内容で伸びる指定なら、親の内容と入れ子の内容の両方に合わせて伸びる（S73）。`@supports` は、機能への対応に依存する宣言を書く規則である（S74）。対応開始の版は MDN の機械可読データによる（D04。時点情報）
- 英語の原文（S73）: "These grids, however, are independent of the parent grid and of each other, meaning that they do not take their track sizing from the parent grid. This makes it difficult to line nested grid items up with the main grid." 日本語は要旨で、MDN の文ではない
- 和文の規則: 本文は 16 CSS px 以上（S27。1 組織の方針）。折り返しの調整（`auto-phrase`・`balance`）は使わず、割る位置はマークアップで決める（「削るもの」）。`lang` の指定は、ブラウザの和文の処理の前提（S15 は `auto-phrase` についてそう述べる）
- 本 skill の目安（出典なし）: 見出しの大きさの式と下限・色・寸法・3 列・字下げ 1 字・breakpoint
- 未検証: Safari・Firefox での見え。ほかの OS・書体での折り返し。文節 `span`（見出しと記事の題）による、スクリーンリーダーでの読み上げ・コピーの区切り（Chrome のアクセシビリティツリーの名前だけ確認した。`headline-subgrid-feature-spec.md` の「描画して確かめたこと」）。見出しの倍率を 200% で 1.5 倍にとどめることが S26（1.4.4）の解釈として足りるか（引用からは判断できない）。`subgrid` の現在の対応の割合（D04 は版のみ。2026-11-16 取得）

## 目的の一文

特集の題を最初の画面で 1 点だけ特大の文字で見せ、続く 3 本の記事の案内を、題の行数が違っても要旨と書き手の行がそろう並びで読ませる。

## 削るもの

| 削るもの | 理由 |
|---|---|
| 記事の題・見出しの全部を大きくすること | 声を出す場所は 1 点にし、ほかは静かにする（S70）。大きさの段階は 3 つに絞る |
| 画像・背景・動き | 目的は文字の構図。動きや画像は別の例・別の担当（本 skill の範囲外） |
| 見出しを画像に書き出すこと | 拡大・翻訳・検索に耐えない（S26）。実テキストで組む |
| 記事の案内の固定高・`min-height` | 利用者が拡大・上書きすると欠ける（S25）。行の高さは `subgrid` が内容に合わせて決める |
| 同じ角丸・同じ影の箱で区切ること | 区切りは上の罫線 1 本で足りる。箱にすると、題と要旨の差ではなく箱が主役になる（本 skill の整理。S69 は、同じ角丸・同じ影の束を既定値の例に挙げる） |
| 欧文の大文字ラベル・装飾の記号 | この特集の語には要らない。16 CSS px 未満の文字を作らない（S27） |
| 折り返しの調整（`auto-phrase`・`balance`・`line-break: strict`） | 目的は見出しと行の共有で、折り返しの調整ではない。`auto-phrase` は短い文（見出し・詩）向けの機能で（S15・S20）、対応が割れ（D01）、効く環境で題が「声に／出して読む」、リードが「短歌・／詩・掌編を」のように言い回しの途中で割れる描画があった（本 skill の確認）。割る位置は `span`（見出し・題）で決める |
| 高さをそろえるための JavaScript | `subgrid` で足りる。使えない環境では、そろわなくても読める姿にする |

## 構成

### 方向性のメモ（作る前に書いた文章）

- 目的: 寝る前に開く人に、この特集は「短い言葉を、静かに読む」ものだと最初の画面で伝え、3 本のうち 1 本を選ばせる
- 読み手と媒体: スマートフォン（幅 320〜412 CSS px）とデスクトップ。暗い部屋でも読める配色（ダークの設定に応える）。言語は和文のみ
- トーン（言葉）: 静けさ・夜・間（ま）。形容詞ではなく、題と要旨の言葉から出す
- 色: 文字と地は明暗の 2 組（ライト・ダーク）で、すべての文字を 4.5:1 以上にする（値は `headline-subgrid-feature-spec.md` の「仕様」のコントラスト比の表）。差し色は青緑 1 色を、「特集」の語と上の罫だけに使う
- 書体: 見出しと記事の題は明朝系の太い 700、本文はゴシック系。システム書体だけを使い、配信の許諾の問題を持ち込まない（他の OS での字面は未検証）
- サイズの段階: 3 つ。特大の見出し（1 点）、記事の題、本文と補助。補助の文字も 1 rem 以上にして、色で差を付ける。S34 は 1 ページ 2 サイズを原則とし、例外を認める（欧文の事務所の内規。[event-poster.md](event-poster.md) と同じく目安として借りる）。本例は、題と本文の 2 段に、見せ場の 1 点を足した形で、表現を認める側（S44。B。標語として扱い、Carson 本人の発言としては使わない）の選択である
- 構図: 土台は左端の 1 本の線と、記事 3 本の 3 列。見出しは左端から 2 行に組み、広い画面では 2 行目を 1 字分下げる（崩すのはここ 1 か所）。記事の案内は 3 本で、行の高さを共有する
- 参照の扱い: 特定の誌面・サイトを参照していない。参照があるなら、抜くのは技法（段の組み方・大きさの段階）と判断で、見た目は写さない

### 既定の案との比較（S70 の見直し）

同種の依頼で出がちな案との比較は、本 skill の推測である（出がちな案の調査はしていない）。

| 項目 | 出がちな案 | 本案 | 変えた理由 |
|---|---|---|---|
| 見出しの重さ | 見出しがどれも大きな太字で、どれが主役か分からない | 特大は特集の題の 1 点だけ。記事の題は 1.5 rem | 声を出す場所を 1 点にする（S70） |
| 地の色と差し色 | 温かい cream の地＋セリフ体＋テラコッタ（S69 の第 1 項） | ほぼ無彩色の明るい地＋明朝の見出し＋青緑の細い罫 | 夜に読む特集で、暖色の地を避け、差し色だけ寒色（青緑）にした。理由は題材から言える |
| 記事の案内 | 同じ角丸・同じ影のカードの束（S69 の第 4 項） | 上の罫線 1 本と、行の共有 | 題・要旨・書き手の差を、罫と余白で見せる |

S69 は、これらは一部の依頼では妥当で、既定値であって選択でないことが問題だと述べる。避ける定番も、一斉に使えば次の定型になりうる（本 skill の推測）。固定の禁止リストにはしない。

### 組み立て

```text
 広い画面（3 列）                                     狭い画面（1 列）
+--------------------------------------------+      +----------------+
| 灯台通信                          第 7 号  |      | 灯台通信 第7号 |
|============================================|      |================|
| 特集                                       |      | 特集           |
| 夜に読む、                                 |      | 夜に読む、     |
|    短い言葉        (2 行目は 1 字下げ)     |      | 短い言葉       |
| リード（30 em まで）                       |      | リード         |
| +---------+ +---------+ +---------+        |      |----------------|
| | 題      | | 題      | | 題      |  行 1  |      | 題             |
| |         | | 題(2行) | | 題(2行) |        |      | 要旨           |
| | 要旨    | | 要旨    | | 要旨    |  行 2  |      | 書き手         |
| | 書き手  | | 書き手  | | 書き手  |  行 3  |      | （2・3 本目も）|
| +---------+ +---------+ +---------+        |      +----------------+
+--------------------------------------------+
```

- 見出しは 2 つの句（「夜に読む、」「短い言葉」）を 1 行ずつにする。句はさらに文節（「夜に」「読む、」「短い」「言葉」）の `span`（`inline-block`）に分け、幅が足りない拡大時（320 px・200% など）だけ文節の間で折り返す。文節の途中では割らず、はみ出させない。名前や読み上げの区切りは`headline-subgrid-feature-spec.md` の「描画して確かめたこと」を参照
- 記事の題も、言い回しの単位（「眠れない夜に、」「声に出して読む」「詩集のはなし」。題 1 は「窓ぎわの短歌」）を `span`（`inline-block`）にして、単位の間で折り返す。単位はさらに文節（「眠れない」「夜に、」など）の `span` に分け、幅が足りない拡大時（200% など）だけ文節の間で折り返す。文節の途中では割らない。名前の区切りと下線は`headline-subgrid-feature-spec.md` の「描画して確かめたこと」を参照
- 記事 3 本は、行 1（題）・行 2（要旨）・行 3（書き手）の 3 つのトラックを共有する。行 2 は余りを受ける（`1fr`。本 skill の目安）

## 仕様

「仕様」の節（出典あり・本 skill の目安（出典なし）・対応状況と、無いときの見え方・試した案・コントラスト比・描画して確かめたこと）は [headline-subgrid-feature-spec.md](headline-subgrid-feature-spec.md) に分けた。

## 文言

| 場所 | 文言 | 理由 |
|---|---|---|
| 特集の題 | 夜に読む、短い言葉 | 2 つの句。読点で区切り、行の単位にする。拡大時は句の中の文節（夜に／読む、／短い／言葉）で折り返す |
| リード | 眠る前の十分間に読める、三つの文章。短歌・詩・掌編を、書き手の言葉とあわせて案内する。 | 1 文目で数と時間、2 文目で中身。文末は「案内する」の常体 |
| 記事の題 | 窓ぎわの短歌／眠れない夜に、声に出して読む詩集のはなし／終電のあとで読む、三行の物語 | 題によって 1〜3 行になる長さにして、行の共有の効果を見せる（960〜1024 px で 1・3・2 行、1440 px で 1・2・1 行）。100% で言い回しの途中で割れないよう、単位を `span` にし、200% では文節の `span` の間で折り返す |
| 書き手の行 | 柏木 澄（架空）・読了 5 分 | 名前と所要時間を 1 行で。実在の人物は含まない |
| 注記 | なし | 見せ場には注を置かない |

## コード断片

外部の CDN・スクリプト・フォント・画像ファイル・計測は使わない。書体は端末にあるものだけを使う。`viewport` に拡大を止める指定を入れない。動きは無く、JavaScript も使わない。リンク先（`#p1` など）は仮である。下の CSS は、HTML の `<head>` に `<style>` として入れる（外部の CSS ファイルでもよい）。

```html
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>特集 夜に読む、短い言葉｜灯台通信（架空）</title>
</head>
<body>
<header class="mast">
  <a class="mast-name" href="#top">灯台通信</a>
  <p class="mast-issue">第 7 号</p>
</header>
<main id="top">
  <section class="feature" aria-labelledby="ft">
    <p class="kicker">特集</p>
    <h1 id="ft"><span><span>夜に</span><span>読む、</span></span><span><span>短い</span><span>言葉</span></span></h1>
    <p class="lead">眠る前の十分間に読める、三つの文章。短歌・詩・掌編を、書き手の言葉とあわせて案内する。</p>
    <ol class="pieces">
      <li class="piece">
        <h2><a href="#p1"><span><span>窓ぎわの</span><span>短歌</span></span></a></h2>
        <p class="sum">三十一文字を、灯りを消す前に一首だけ。選んだ十首を、朝と夜の読み方の違いとともに。</p>
        <p class="by">柏木 澄（架空）・読了 5 分</p>
      </li>
      <li class="piece">
        <h2><a href="#p2"><span><span>眠れない</span><span>夜に、</span></span><span><span>声に</span><span>出して</span><span>読む</span></span><span><span>詩集の</span><span>はなし</span></span></a></h2>
        <p class="sum">声に出すと、目で読むより遅くなる。その遅さが、夜の呼吸に合う理由を、三冊の詩集から考える。</p>
        <p class="by">水野 凪（架空）・読了 8 分</p>
      </li>
      <li class="piece">
        <h2><a href="#p3"><span><span>終電の</span><span>あとで</span><span>読む、</span></span><span><span>三行の</span><span>物語</span></span></a></h2>
        <p class="sum">三行で終わる掌編を、改行の位置まで含めて味わう。短い物語の末尾に、読後の余韻が集まる。</p>
        <p class="by">森川 灯（架空）・読了 3 分</p>
      </li>
    </ol>
  </section>
</main>
</body>
</html>
```

```css
:root {
  color-scheme: light dark;
  --bg: #f1f2ee; --text: #1b1f24; --text-2: #4a525c; --accent: #0f5c63;
  --serif: "Hiragino Mincho ProN", "Yu Mincho", "Noto Serif CJK JP", serif;
  --sans: "Hiragino Sans", "Yu Gothic", "Noto Sans CJK JP", system-ui, sans-serif;
  --gutter: clamp(1rem, 4vw, 4rem); --gap: clamp(1rem, 2.5vw, 2rem);
}
@media (prefers-color-scheme: dark) {
  :root { --bg: #101418; --text: #e8ebee; --text-2: #aeb6bf; --accent: #6fc3c9; }
}
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text); font: 1rem/1.75 var(--sans); }
a { color: inherit; text-underline-offset: 0.2em; }
:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }

.mast { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 0 1rem;
        padding: 0.5rem var(--gutter); }
.mast a, .mast p { margin: 0; min-block-size: 2.75rem; display: inline-flex; align-items: center; }
.mast-name { font-family: var(--serif); font-weight: 700; text-decoration: none; }

.feature { max-inline-size: 90rem; margin-inline: auto;
           padding: clamp(1.5rem, 5vw, 4rem) var(--gutter) clamp(3rem, 8vw, 6rem); }
.kicker { margin: 0 0 1rem; padding-block-start: 0.75rem;
          border-block-start: 4px solid var(--accent); color: var(--accent); font-weight: 700; }

/* 見せ場の 1 点。5 字に字間の上書き（0.12em）を足した幅が内容幅に収まる大きさを上限にする。
   下限は記事の題（1.5rem）の 1.5 倍で、320px・200% の内容幅に「読む、」（3 字）が字間の上書き込みで入る大きさ。
   2 つの句は 1 行ずつ。幅が足りない拡大時だけ、句の中の文節の間で折り返す（文節の途中では割らない） */
h1 { margin: 0; font-family: var(--serif); font-weight: 700; line-height: 1.15;
     font-size: 2.25rem; font-size: max(2.25rem, min(9rem, calc((100vw - 2 * var(--gutter)) / 6))); }
h1 > span { display: block; }
h1 span span { display: inline-block; }   /* 文節の単位。拡大時の折り返し位置 */
.lead { max-inline-size: 30em; margin: 1.5rem 0 3rem; color: var(--text-2); }

.pieces { display: grid; grid-template-columns: minmax(0, 1fr); gap: 2rem;
          margin: 0; padding: 0; list-style: none; }
.piece { display: flex; flex-direction: column; max-inline-size: 36em; border-block-start: 2px solid var(--text);
         padding-block-start: 0.75rem; }
.piece h2 { margin: 0 0 0.5rem; font-family: var(--serif); font-size: 1.5rem; line-height: 1.4; font-weight: 700; }
/* 題は言い回しの単位で折り返し、幅が足りない拡大時だけ、その中の文節の間で折り返す（外側と内側の両方に効く）。
   inline-block の中へ下線は伝わらないので、リンクの下線を継承させる */
.piece h2 span { display: inline-block; text-decoration: inherit; }
.piece p { margin: 0; }
.piece .by { margin-block-start: auto; padding-block-start: 0.75rem; color: var(--text-2); }

@media (min-width: 60em) {
  h1 > span + span { margin-inline-start: 1em; }
  .pieces { grid-template-columns: repeat(3, minmax(0, 1fr)); column-gap: var(--gap); }
  .piece { max-inline-size: none; }
}
/* 対応する環境では、3 つの記事が同じ行の高さを共有する。題が何行でも、要旨の頭と書き手の行がそろう */
@supports (grid-template-rows: subgrid) {
  @media (min-width: 60em) {
    .pieces { grid-template-rows: auto 1fr auto; row-gap: 0; }
    .piece { display: grid; grid-row: 1 / span 3; grid-template-rows: subgrid; }
  }
}
```

## 初見検証

初めて見る人に、説明なしで答えてもらう設計である（実験の結果ではない）。上の 3 つが本題で、最後の 1 つは補助。

| 問い | 期待する答え | 確認する場所 |
|---|---|---|
| 何に注意するか | 「夜に読む、短い言葉」という特集の題 | 特大の見出し（最初の画面） |
| 何を操作できるか | 3 本の記事の題（リンク） | 記事の案内の題 |
| どう操作するか | 題を押して記事へ進む。下線がリンクの手がかり | 題の下線 |
| どの要素に最初に目が行ったか | 特集の題か。記事の題が先に来たら、特大が足りないか、記事が強すぎる | 目安。実機の読み手で確かめる |

加えて、幅 320 CSS px で、見出しが句ごとの 2 行で、記事の題が 100% で言い回しの途中で割れていないかを見る。ルートの文字を 200% にした 320 px では、見出しが文節の間（「夜に／読む、／短い／言葉」の 4 行）で折り返し、記事の題も文節の間で折り返して、文節の途中で割れていないかも見る。記事の題 3 本とも下線があるかも見る。

## 点検

- 声を出す場所: 特大の文字は特集の題 1 点だけで、記事の題・リード・書き手は本文の段階（1 rem 以上）。大きさの段階は 3 つ
- 折り返し: 通常の幅で、見出しは「夜に読む、」「短い言葉」の 2 行で、記事の題は言い回しの単位の間で折り返す。200% で幅が足りないときは、見出しも記事の題も文節の間で折り返す（名前が文節ごとに区切られる代償は`headline-subgrid-feature-spec.md` の「描画して確かめたこと」）。記事の題の 3 本とも、リンクの下線が描かれる（`span` の中へ継承させる）。リード・要旨は和文の通常の折り返し（字の間）で、言葉の途中で割れうる。割れ方が気になる語は、文言を調整する
- 行の共有: 広い画面（60 em 以上）で、3 本の要旨の頭と書き手の行が同じ高さにある。題が 1 行でも 2 行でも、そろう
- 非対応側: `subgrid` を偽にした描画で、要旨の頭はずれるが、内容は欠けず、書き手の行は下にそろう
- 拡大・上書き: 320 px で、ルートの文字を 200% にしても、要素の右端が画面内に収まる（S26）。字間 0.12 em・語間 0.16 倍・行間 1.5・段落間 2 倍（S25 の試験値）を当てても同じ。固定高・固定幅の枠は置いていない
- 序列: 200% でも見出しが記事の題より大きく、序列が逆転していない（見出しの下限が `rem` 基準で記事の題の 1.5 倍）。拡大しても見出しは大きくなるが、2 倍にはならない（320 px で 1.5 倍。1.5 倍にとどめるのは本 skill の判断で、S26（1.4.4）の解釈としては未照合。`headline-subgrid-feature-spec.md` の仕様の見出しの大きさを参照）
- フォーカス: 2 行にわたるリンクの輪郭は、行ごとに分かれる（許容）
- コントラスト: すべての文字が 4.5:1 以上（ライト・ダークとも。S67）
- 失敗パターン: 欧文の助言の直輸入（左そろえ・イタリック・字間の既定化）をしていない。見出しを画像にしていない（S26）。試験値を既定値にしていない（S25）
- 推測の明示: 見出しの大きさの式・3 列の幅・色は出発点の目安で、この特集の読み手での実測ではない。他の OS・書体での折り返し、Safari・Firefox での見えは未検証。`subgrid` の対応は版の時点情報（D04）で、使う直前に再確認する

## この例の出典

S15、S20、S25、S26、S27、S34、S44、S67、S69、S70、S73、S74、D01、D04。台帳は `../references/sources.md`。
