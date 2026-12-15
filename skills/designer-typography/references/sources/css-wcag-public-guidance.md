# designer-typography 出典台帳: CSS・WCAG と公的な指針

`../sources.md` から分けたファイル。S12〜S29の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

### S12 W3C CSS Text Module Level 4（Working Draft）text-spacing-trim

> Controls spacing around CJK punctuation characters on the same line within the same inline formatting context using a set of character-class-based rules, allowing them to be set halfwidth or fullwidth based on their position and neighbors within the line.


- 媒体・日付: W3C Working Draft, 2026-08-14（§8.5 CJK Punctuation Spacing）。編者に Koji Ishii（Invited Expert）ほか
- URL: https://www.w3.org/TR/2026/WD-css-text-4-20260814/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 約物の前後の空きを半角・全角に切り替える仕様（JLREQ の約物配置規則に対応）。作業草案（WD）で、仕様としての安定度は Recommendation と異なる。実装状況は D01

### S13 W3C CSS Text Module Level 4（Working Draft）text-autospace

> Controls spacing between adjacent characters on the same line within the same inline formatting context using a set of character-class-based rules, allowing for automatic control over inter-script spacing and for spacing around punctuation.

> This property has no effect on the underlying content, and must not affect the content of a plain text copy & paste operation.

> The amount of space introduced by these keywords is 1/8 of the CJK advance measure, i.e 0.125ic if the used value of font-size is same as its computed value

> Because these spaces are inserted by default (through the initial value, normal ), CSS uses 1/8ic in order to be conservative in its interference.

> Spacing conventions vary, but values typically range from 1/4ic to as low as 1/8ic, with 1/4ic being more common in historical contexts due to metal type limitations and 1/6ic or thinner being more common in proportional typesetting.


- 媒体・日付: W3C Working Draft, 2026-08-14（§8.4 Automatic Contextual Spacing）
- URL: https://www.w3.org/TR/2026/WD-css-text-4-20260814/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 和欧文の間の自動空き。内容（テキスト）は変えず、コピーにも影響しない。空き量の既定は CJK の 1 字幅（ic）の 1/8（0.125ic）で、仕様は「慣習は 1/4ic から 1/8ic まで幅があり、1/4ic は金属活字の制約に由来して歴史的に多く、プロポーショナルな組版では 1/6ic 以下が多い」と注記する。出版の和欧文の間の空き（四分アキなど）をそのまま再現する設定ではなく、控えめな既定値である。手で半角スペースを入れる運用との二重空きに注意（Chrome の記事は、明示的な空白があれば挿入しないと述べる。S20）

### S14 W3C CSS Text Module Level 4（Working Draft）hanging-punctuation

> This property determines whether a punctuation mark, if one is present, hangs and may be placed outside the line box (or in the indent) at the start or at the end of a line of text.

> Note: If there is not sufficient padding on the block container, hanging-punctuation can trigger overflow.


- 媒体・日付: W3C Working Draft, 2026-08-14（§9.2.1）
- URL: https://www.w3.org/TR/2026/WD-css-text-4-20260814/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ぶら下げの仕様。ブロックコンテナに余白（padding）が無いとオーバーフローし得るとの注意あり

### S15 W3C CSS Text Module Level 4（Working Draft）word-break: auto-phrase

> Behaves the same as normal , except that this value directs the user agent to perform language-specific content analysis to prioritize keeping natural phrases (of multiple words) together.

> the same results can be achieved automatically by using word-break: auto-phrase (assuming the content language is specified).


- 媒体・日付: W3C Working Draft, 2026-08-14（§6.1 word-break）
- URL: https://www.w3.org/TR/2026/WD-css-text-4-20260814/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 文節区切りの自動改行。内容の言語（`lang`）が前提。仕様の例は見出し「窓ぎわのトットちゃん」。実装状況は D01

### S16 W3C CSS Text Module Level 4（Working Draft）text-wrap-style: balance / pretty

> Line breaks are chosen to balance the remaining (empty) space in each line box, if better balance than auto is possible.

> Specifies the UA should bias for better layout over speed, and is expected to consider multiple lines when making break decisions.

> The precise set of improvements is user agent dependent


- 媒体・日付: W3C Working Draft, 2026-08-14（§5.4 text-wrap-style）
- URL: https://www.w3.org/TR/2026/WD-css-text-4-20260814/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: balance は行ごとの余りをならし、pretty は複数行を見て改行を選ぶ。pretty の改善内容は UA 依存で、和文でどう効くかは仕様に書かれていない。和文の見出しの改行は auto-phrase のほうが目的に近い（本 skill の整理）

### S17 W3C CSS Text Module Level 3 line-break

> This property specifies the strictness of line-breaking rules applied within an element: especially how wrapping interacts with punctuation and symbols.

> Breaks text using the least restrictive set of line-breaking rules. Typically used for short lines, such as in newspapers.


- 媒体・日付: W3C Candidate Recommendation Draft, 2026-08-14（§5.2 line-break）。取得ページの上位 URL は https://www.w3.org/TR/css-text-3/
- URL: https://www.w3.org/TR/2026/CRD-css-text-3-20260814/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: `line-break` は禁則の厳格さの切り替え。loose は新聞のような短い行向け、という仕様の説明は、JLREQ が新聞は行長が短いので緩める（S04）と述べる点と対応する

### S18 MDN Web Docs「word-break」「text-wrap-style」

> Has the same effect as word-break: normal except that language-specific analysis is performed to improve word breaks by not placing them in the middle of natural phrases.


- 媒体・日付: MDN（コミュニティ編集。取得日時点の版）。text-wrap-style は https://developer.mozilla.org/en-US/docs/Web/CSS/text-wrap-style
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/word-break
- 取得日: 2026-11-15
- 検証区分: A
- 備考: auto-phrase の MDN の説明。MDN の互換性表は JS 描画のため本文取得では取れず、実装状況は機械可読の BCD（D01）を使った

### S19 MDN Web Docs「text-wrap-style」

> Because counting characters and balancing them across multiple lines is computationally expensive, this value is only supported for blocks of text spanning a limited number of lines (six or less for Chromium and ten or less for Firefox).

> This is intended for body copy where good typography is favored over performance (for example, when the number of orphans should be kept to a minimum).


- 媒体・日付: MDN（取得日時点の版）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/text-wrap-style
- 取得日: 2026-11-15
- 検証区分: A
- 備考: balance は行数が少ない塊（Chromium 6 行以下・Firefox 10 行以下）にしか効かない。pretty は本文向けで、孤立行（orphans）を減らす用途を例示する。数値は MDN の記述で、実装の将来変更は時点情報

### S20 Chrome for Developers「Introducing four new international features in CSS」

> in short text such as headings or poems, it is preferable to wrap lines at natural phrase boundaries (In Japanese, this boundary is called "Bunsetsu").

> The boundary detection is performed by a machine learning engine, and therefore it may not result in what you intend.

> A <wbr> tag or Zero Width Space ( &ZeroWidthSpace; ) enforces a breakable point, and Zero Width Joiner ( &zwj; ) prevents a break.

> Small spacings when switching from and to non-Han ideographic scripts often help readability.

> Note: Chrome doesn't insert the spacing if there are explicit space characters around different scripts, so you don't have to worry about fixing existing content.


- 媒体・日付: Chrome for Developers ブログ（執筆は Jack J。掲載日は取得本文に無い。内容は Chrome 119〜120 の時期）
- URL: https://developer.chrome.com/blog/css-i18n-features
- 取得日: 2026-11-15
- 検証区分: A
- 備考: auto-phrase は短い文（見出し・詩）向けで、機械学習による区切りは意図どおりにならない場合があり、`<wbr>` で手当てする。記事内の実装状況の記述（text-autospace は Chrome 120 のフラグ付き、text-spacing-trim は開発中）は取得日時点で古く、BCD（D01）と食い違う。状況は BCD を優先する。`&ZeroWidthSpace;`・`<wbr>` はページ上のコード例の表記で、取得テキストにもこの文字列のまま含まれる

### S21 MDN Web Docs「Variable fonts guide」

> Variable fonts are an evolution of the OpenType font specification that enables many different variations of a typeface to be incorporated into a single file, rather than having a separate font file for every width, weight, or style.


- 媒体・日付: MDN（取得日時点の版）
- URL: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_fonts/Variable_fonts_guide
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 可変フォントの定義。和文の可変フォントはファイルサイズと軸の設計が別論点（出典未取得）

### S22 Microsoft Learn「OpenType Font Variations Overview」

> Font variation mechanisms for fonts using TrueType outlines were first introduced by Apple in “TrueType GX”.


- 媒体・日付: Microsoft Learn（OpenType 仕様の本文。取得日時点の版）
- URL: https://learn.microsoft.com/en-us/typography/opentype/spec/otvaroverview
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 可変フォントの技術的な出自（Apple の TrueType GX）。OpenType 1.8 で OpenType Font Variations として規定されたことは本文の別箇所にあるが、年は本文から確認していない（2016 年と言われるが未検証。`unverified.md` の「未検証・伝聞」を参照）

### S23 W3C WCAG 2.2 達成基準 1.4.8 視覚的提示（Level AAA）

> Width is no more than 80 characters or glyphs (40 if CJK).

> Text is not justified (aligned to both the left and the right margins).

> Line spacing (leading) is at least space-and-a-half within paragraphs, and paragraph spacing is at least 1.5 times larger than the line spacing.


- 媒体・日付: W3C Recommendation（WCAG 2.2。取得日時点の最新版）
- URL: https://www.w3.org/TR/WCAG22/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Level AAA（最上位）の基準で、Level A・AA の適合には要らない。これらは「利用者がそう選べる仕組みがあること」の要求で、既定の見た目をこうせよという要求ではない（同 SC の Note 1。Understanding の同旨は S24）。80 字・40 字は Web 向けの基準で、JLREQ の 40 字（書籍。S02）とは根拠が別

### S24 W3C「Understanding Success Criterion 1.4.8: Visual Presentation」

> Studies have shown that Chinese, Japanese and Korean (CJK) characters are approximately twice as wide as non-CJK characters when both types of characters are displayed with characteristics that achieve the same readability, so the maximum line width for CJK characters is half that of non-CJK characters.

> Content is not required to use these values. The requirement is that a mechanism is available for users to change these presentation aspects.


- 媒体・日付: W3C WAI の解説文書（Understanding WCAG 2.2。規範ではない）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: CJK を 40 とする根拠は「CJK の字は非 CJK の約 2 倍幅」という説明で、どの研究かは本文に示されていない（Understanding 本文の出典欄は未確認）。Understanding は規範ではなく解説。80 字／40 字は上限であって推奨値ではない

### S25 W3C WCAG 2.2 達成基準 1.4.12 テキストの間隔

> Line height (line spacing) to at least 1.5 times the font size; Spacing following paragraphs to at least 2 times the font size; Letter spacing (tracking) to at least 0.12 times the font size; Word spacing to at least 0.16 times the font size.

> Human languages and scripts that do not make use of one or more of these text style properties in written text can conform using only the properties that exist for that combination of language and script.

> Content is not required to use these text spacing values. The requirement is to ensure that when a user overrides the authored text spacing, content or functionality is not lost.


- 媒体・日付: W3C Recommendation（WCAG 2.2、Level AA）
- URL: https://www.w3.org/TR/WCAG22/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1.5／2／0.12／0.16 は「利用者が上書きしても内容や機能が失われない」ことを確かめる試験値で、制作側がこの値で組めという指定ではない（Note 1）。和文のベタ組（字間 0）に letter-spacing 0.12em を既定にする根拠にはならない。Exception は、ある言語・文字体系が使わない性質は除外してよいと述べる

### S26 W3C「Understanding Success Criterion 1.4.4: Resize Text」

> Except for captions and images of text , text can be resized without assistive technology up to 200 percent without loss of content or functionality.


- 媒体・日付: W3C WAI の解説文書（Understanding WCAG 2.2）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1.4.4（Level AA）の達成基準の文。固定 px の組版や画像化した文字が、拡大で崩れる設計への制約になる

### S27 デジタル庁デザインシステムβ版「タイポグラフィ（概要）」

> デジタル庁デザインシステムでは、書体（Typeface）には可読性や視認性が高いサンセリフを選定しています。

> 「Noto Sans JP」と等幅フォントの「Noto Sans Mono」を採用します。

> なおこれは、OSやデバイスネイティブのシステムフォントの使用を制限するものではありません。

> 視認性、可読性の観点から、基本的にフォントサイズは16 CSS px以上で使用します。

> 一般的なウェブサイトの本文や見出しで使用される行間（本文の行間としては最低限度）

> 一般的なウェブサイトの本文で使用する、心理的負荷の軽減を考慮した行間。採用するグリッド幅やフォントサイズに応じて170%と使い分ける

> 各ブラウザのデフォルトスタイルでは、ルビの文字サイズはルビがつけられる側のテキストの50%（文字の面積としては4分の1）になっています。

> 150% 一般的なウェブサイトの本文や見出しで使用される行間（本文の行間としては最低限度）

> 170% 一般的なウェブサイトの本文で使用する、心理的負荷の軽減を考慮した行間

> 175% 一般的なウェブサイトの本文で使用する、心理的負荷の軽減を考慮した行間。採用するグリッド幅やフォントサイズに応じて170%と使い分ける

> 可読性や視覚的な認知負荷等を考慮し、読み物コンテンツにおける本文テキストの行ボックスの高さ（行高）はフォントサイズに対して少なくとも1.5倍を維持することを推奨します。


- 媒体・日付: デジタル庁デザインシステムβ版 v2.18.2（取得日時点。ページの更新表示は 2026-08-05）
- URL: https://design.digital.go.jp/dads/foundations/typography/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 日本の政府系ウェブサイトの数値の一例。表の 150% を「本文の行間としては最低限度」、170% と 175% を「心理的負荷の軽減を考慮した行間」と位置づけ、本文は 16 CSS px 以上。Noto Sans JP を採用。行長・段組の数値は同ページに無い。これは一つの組織の設計方針で、日本語組版の一般解ではない。引用の 150%・170%・175% は、同ページの表の行（値と用途の説明が隣り合うセル）をそのまま並べた。「本文は少なくとも 1.5 倍を維持することを推奨」の文も引用に含めた

### S28 デジタル庁デザインシステムβ版「タイポグラフィ（概要）」日本語フォントとイタリック

> 日本語フォントは通常、イタリック体の書体をもたないため、CSSでイタリック（ font-style:italic ）を適用しても標準のフェイスを傾けただけの斜体（ font-style:oblique ）と同等の表示となり可読性に劣ります。


- 媒体・日付: 同上
- URL: https://design.digital.go.jp/dads/foundations/typography/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 欧文のイタリックを和文に直輸入した場合の弊害の公的な記述。和文の強調は太さ・圏点・かぎ括弧などの別手段を使う（本 skill の整理）

### S29 文化庁（文化審議会建議）「公用文作成の考え方」（令和 4 年 1 月）

> 「現代仮名遣い」（昭和61年内閣告示第１号）による漢字平仮名交じり文を基本とし、特別な場合を除いて左横書きする。

> ただし、一つの文書内でどちらかに統一する。

> 他の符号を用いる場合には、文書内で用法を統一し、濫用を避ける。

> 読みやすい印刷文字を選ぶ。


- 媒体・日付: 文化審議会建議（2022-01-07）。PDF は `pdftotext` で抽出。段組みの PDF のため、語間に余分な空白が入る箇所があり、日本語の引用は空白を除いて照合した
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 公用文の表記の原則。横組み（引用の語は「横書き」）では読点に「，」を使ってもよいが、一文書内でどちらかに統一する、符号は統一して濫用を避ける、など。公用文向けの規範で、民間の文書に義務ではない。縦組み・横組みの組版そのもの（行長・行間）は扱わない
