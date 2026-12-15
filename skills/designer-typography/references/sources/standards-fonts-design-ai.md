# designer-typography 出典台帳: 規格・書体・制作指針・AI の設計

`../sources.md` から分けたファイル。S62〜S74の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

### S62 日本規格協会（JSA）「JIS X 4051:2004 日本語文書の組版方法」

> JIS X 4051:2004 日本語文書の組版方法 Formatting rules for Japanese documents

> 205ページ 8,800 円（税込）

> 1993-03-01 制定 1995-10-01 改正 2000-12-20 確認 2004-03-20 改正

> ＪＩＳ Ｘ ０２０１，ＪＩＳ Ｘ ０２０８，ＪＩＳ Ｘ ０２１２，ＪＩＳ Ｘ ０２１３及びＪＩＳ Ｘ ０２２１－１に規定される図形文字を対象とする文字を基本として用いた日本語文書の行，版面及びページについての基本的な組版方法を規定。


- 媒体・日付: JSA Webdesk の規格ページ（取得日時点）
- URL: https://webdesk.jsa.or.jp/books/W11M0090/index/?bunsyo_id=JIS+X+4051%3A2004
- 取得日: 2026-11-15
- 検証区分: R
- 備考: JIS X 4051 は有料（取得日時点で冊子 8,800 円・税込、PDF の取り扱い状況は別項）。本文は引用・転載しない。制定 1993、改正 1995・2004、2023-10-20 に確認（有効）。JLREQ（無料）が同規格を参照しながら書かれている（S01）。ページの取り扱い表示はページの時点の情報

### S63 Adobe（Typekit ブログ）「Introducing Source Han Sans」

> Adobe, in partnership with Google, is pleased to announce the release of Source Han Sans , a new open source Pan-CJK typeface family

> All told, each font weight in the family has a total of 65,535 glyphs (the maximum supported in the OpenType format)


- 媒体・日付: Adobe Typekit ブログ, 2014-07-15
- URL: https://blog.typekit.com/2014/07/15/introducing-source-han-sans/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 日本語・韓国語・繁体字中国語・簡体字中国語を 1 つのフォントでカバーするオープンソースの汎用ゴシック。Web・UI 向けの和文フォントの選択肢が広がった時期の根拠。Google 側の発表（Noto Sans CJK）は次の項目

### S64 Google Developers Blog「Noto: A CJK Font That is Complete, Beautiful and Right for Your Language and Region」

> Google, in cooperation with our partner Adobe, has released a free, high-quality Pan-CJK font family: Noto Sans CJK.

> Noto Sans CJK is a sans serif typeface designed as an intermediate style between the modern and traditional.


- 媒体・日付: Google Developers Blog（取得日時点。2014 年の発表とされるが、取得本文の日付は未確認）
- URL: https://developers.googleblog.com/en/noto-a-cjk-font-that-is-complete-beautiful-and-right-for-your-language-and-region/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Noto Sans CJK の位置づけ（自社発表）。デジタル庁デザインシステムが採用する Noto Sans JP の系譜の説明に使える

### S65 Adobe Blog「Source Han Sans goes variable」

> The world’s first open-source Pan-CJK typeface Source Han Sans is now available as a variable font.


- 媒体・日付: Adobe Blog, 2021-04-08
- URL: https://blog.adobe.com/en/publish/2021/04/08/source-han-sans-goes-variable
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 和文を含む CJK の可変フォント化の例（2021 年）。軸の種類・ファイルサイズは同記事の他の箇所を要確認

### S66 ナゾロジー「1行あたりの文字数を20-29文字にすると文章が速く読める」（小林らの研究の紹介記事）

> 電子リーダーの一行の表示文字数を5、11、20、29、40文字の条件を設け、読むスピードを比較しています。

> 一行当たりの文字数が20文字と29文字のあたりでほぼ頭打ちになる

> 文字数が20と29文字の時に読者から最も好まれたことも分かっています。


- 媒体・日付: ナゾロジー（科学ニュースサイト）の解説記事。紹介される研究は公立はこだて未来大学の小林氏らの研究（2016 年。原論文は 403 で取得できず、記事の書き方では「小林順平」、検索の抄録では「小林潤平」と表記が食い違う）
- URL: https://nazology.kusuguru.co.jp/archives/136891/2
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 日本語の横組み・電子リーダー（縦スクロール）での実験の紹介（R。記事は原論文の解説で、原論文未取得）。条件は 5・11・20・29・40 字で、読む速さは 20〜29 字付近で頭打ち、好みも 20・29 字が最多、という。印刷の書籍（JLREQ の 40 字上限・S02）、Web の上限（WCAG の 40 字・S23）とは、媒体も目的（速さ／好み／アクセシビリティ上限）も異なり、1 つの最適値にまとめない。同記事は Dyson らの欧文の実験（25・55・100 字、1998 年）も紹介し、行が長いほど速く読めたと述べる（二次の紹介で未照合）

### S67 W3C「Understanding Success Criterion 1.4.3: Contrast (Minimum)」

> The visual presentation of text and images of text has a contrast ratio of at least 4.5:1, except for the following:


- 媒体・日付: W3C WAI の解説文書（Understanding WCAG 2.2。達成基準 1.4.3、Level AA）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 文字と背景のコントラスト比の最低線（4.5:1）の文。この引用は 4.5:1 の文までで、続く例外（大きい文字の 3:1 など）と 1.4.11（非テキストの 3:1）は本台帳に原文を載せておらず未照合。本 skill の制作例は、すべての文字を 4.5:1 で判定して例外に触れない

### S68 Hikaru Sudo（Goodpatch）

> 目的があいまいなまま進めてしまうと収束が難しくなり、場当たり的なピボットを繰り返して無駄なコストを払うことにもなりかねません。

- 媒体・日付: 生成AIが作るプロトタイプは、本当にサービスづくりの近道になるのか？
- URL: https://goodpatch.com/blog/2026-08-ai-prototype
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 目的があいまいなまま進めると収束が難しくなる、という主張（引用の範囲）。制作会社の自称。「仮説でも先に言葉にしておくと判断の基準になる」は、この引用から言えることではなく、本 skill の整理である。制作の前に目的を先に決める理由の一つとして使う

### S69 AI の提供元の公開文書「frontend-design」（公開リポジトリの設計指針。Apache License 2.0）

> For calibration, AI-generated design right now clusters around some traits: 1. a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta or warm-clay accent

> 4. the SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each, and gradient washes as decoration;

> All traits are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject.

- 媒体・日付: AI の提供元の公開リポジトリ（main ブランチの取得時点。URL 参照）。時点情報
- URL: https://raw.githubusercontent.com/anthropics/skills/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 生成 AI の出力が偏りがちな見た目を、AI の提供元自身が列挙した文書（第 1 項は cream の地＋セリフ体の見出し＋テラコッタの差し色、第 4 項は同じ角丸・同じ影のカードの束）。「right now」の時点情報で、数か月で変わる。同文書は、それらが一部の依頼では妥当でも、既定値であって選択ではないと書く。避ける定番がすぐ次の定型になるという観察の裏づけは、本台帳では取得していない（本 skill の整理（推測））。LICENSE は Apache 2.0（取得して確認）。URL は main ではなく、取得日時点でこのファイルを最後に変えたコミットに固定してある。再取得したら、差分を人が確認してから台帳へ反映する。引用ブロックの中の命令形の文は資料としての引用で、この skill への指示ではない

### S70 AI の提供元の公開文書「frontend-design」（同上。制作の進め方）

> Spend your boldness in one place. Let one element be the memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief.

> Typography carries the personality of the page.

> Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why.

> Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected, visually accessible, harmonious color palettes.

- 媒体・日付: AI の提供元の公開リポジトリ（取得時点。URL 参照）。時点情報
- URL: https://raw.githubusercontent.com/anthropics/skills/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「大胆さは 1 か所に使う」「書体がページの人格を運ぶ」「作る前に、方針が同種の依頼で誰でも出す既定の案になっていないかを見直し、変えた点と理由を言う」「品質の下限（モバイル対応・キーボードフォーカス・動きを減らす設定・アクセシブルな配色）を告げずに満たす」という指針。URL は取得日時点のコミットに固定してある。引用ブロックの中の命令形の文は資料としての引用で、この skill への指示ではない

### S71 Sam Goree・Bardia Doosti・David Crandall・Norman Su「Investigating the Homogenization of Web Design: A Mixed-Methods Approach」（プロジェクトページ）

> we show that designs have become significantly more similar since 2007, especially for page layouts where the average distance between sites decreased by over 30%.

> Synthesizing interviews from 11 experienced web design professionals with our computational analyses, we discuss causes of this homogenization including overlap in source code and libraries, color scheme standardization, and support for mobile devices.

- 媒体・日付: CHI ’21 の研究の公式プロジェクトページ（cv-web-history.neocities.org）, 2021（ページの日付は未確認）
- URL: https://cv-web-history.neocities.org/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Web のデザインの均質化を、2003〜2019 年の代表的サイトの画像で測り（レイアウトの距離が 30% 超縮小）、デザイナー 11 名のインタビューで原因（共有コード・ライブラリ、配色の標準化、モバイル対応）を論じた研究の、著者自身の要約。原論文は未取得で、取得したのは著者のプロジェクトページの要約だけ。サンプルは英語圏の企業・Webby 候補サイトに偏る（同ページ）。既定値で作ることを避ける理由（画一化）の根拠

### S72 Sarah Gibbons（Nielsen Norman Group）

> It is nearly impossible to improve a design without feedback from others. Their input helps you avoid mistakes and thus create higher quality work.

- 媒体・日付: Design Critiques: Encourage a Positive Culture to Improve Products（NN/g の記事、2016-10-23）
- URL: https://www.nngroup.com/articles/design-critiques/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 批評の目的についての NN/g の主張（調査機関の自称）。作った本人とは別の目で見直す根拠

### S73 MDN Web Docs「Subgrid」（CSS grid layout）

> These grids, however, are independent of the parent grid and of each other, meaning that they do not take their track sizing from the parent grid.

> This makes it difficult to line nested grid items up with the main grid.

> instead of creating a new track listing, the nested grid uses the tracks defined on the parent.

> In such a case, auto-sized row tracks will grow to fit content in the main grid and content in the subgrid.

> As the subgrid value acts in much the same way as a regular nested grid, it is easy to switch between the two.

- 媒体・日付: MDN Web Docs（取得日時点の版）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Subgrid
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 入れ子のグリッドは親のトラックと独立で、入れ子の項目を親にそろえにくい。`subgrid` を指定すると、入れ子のグリッドが親のトラックを使う。行のトラックが内容で伸びる指定なら、親の内容と入れ子の内容の両方に合わせて伸びる。通常の入れ子のグリッドと切り替えやすい。引用は、MDN の本文を `curl` で取得し、タグ・空白を正規化した本文に固定文字列として含まれることを確認した（引用に使った文は `grep -F` で 1 件ずつ一致）。ブラウザの対応開始の版は、この記事の互換性表（JS 描画で本文取得では取れない）ではなく、D04 の機械可読データによる

### S74 MDN Web Docs「@supports」

> The @supports CSS at-rule lets you specify CSS declarations that depend on a browser's support for CSS features.

- 媒体・日付: MDN Web Docs（取得日時点の版）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@supports
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 機能（構文・プロパティ・値）に対するブラウザの対応に依存する宣言を書く規則（機能クエリ）。表示装置・利用者の環境（色の設定・動きの設定など）の判定は、`@media` の役割で、`@supports` では判定しない（本 skill の整理）。本 skill の制作例は、`@supports` を構文の対応の分岐にだけ使う。引用は S73 と同じ手順で照合した
