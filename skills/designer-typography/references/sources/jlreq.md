# designer-typography 出典台帳: 日本語組版処理の要件（JLReq）

`../sources.md` から分けたファイル。S01〜S11の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

## 引用の台帳


### S01 W3C「Requirements for Japanese Text Layout」（日本語組版処理の要件）1.3 執筆方針

> In principle, all character frames of ideographic (cl-19) , hiragana (cl-15) and katakana (cl-16) characters used in Japanese composition are designed in a square box, and these characters are composed without intervening spacing (i.e. set solid).

> It does not fully cover all issues of the Japanese composition system, but mainly discusses the differences from Western composition systems.

> It explicitly refers to JIS X 4051 "Formatting rules for Japanese documents" as much as possible.

> 活字組版 の時代から，縦組・横組共用の印刷用文字の配置方向を変えるだけで，縦組と横組の組版が可能


- 媒体・日付: W3C Working Group Note, 2020-08-11（日本語版と英語版が 1 つの文書に併記）。編者に千葉弘幸・小林龍生・小野澤賢三・Richard Ishida ほか
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 和文組版の出発点（正方形の字面・ベタ組）と、この文書が JIS X 4051 を参照して書かれ、欧文組版との差分を主題にしていることの根拠。文書は日本語・英語併記の 1 ファイルで、`?lang=ja` を付けても同一の本文が返る。日本語の本文は同じ箇所に併記されている。最後の引用は、字面が正方形であるため、活字組版の時代から文字の配置方向を変えるだけで縦組み・横組みの両方が組めた、という説明（日本語側の本文）

### S02 W3C 日本語組版処理の要件 2.4.2 基本版面の設計（文字サイズ・行長・行間）

> Generally 9 point (about 3.2mm) type is common. Except for specialized publications such as dictionaries, the minimum size of type is 8 point (about 2.8mm).

> In Western text layout, 10 point (about 3.5mm) or 12 point (about 4.2mm) type is common. This is mainly because of a difference in design principles between Japanese and Latin characters.

> The best line length ( number of characters per line ) is around 52 characters, maximum, in vertical writing mode, and 40 characters, maximum, in horizontal writing mode.

> If the trim size would take lines beyond the recommended length, consider using a multi-column format and making the line length shorter.

> Use the same amount of line gap throughout the book, except for special cases.


- 媒体・日付: W3C Working Group Note, 2020-08-11（§2.4.2）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 書籍（印刷）向けの数値。行長は横組み 40 字・縦組み 52 字が上限の目安（「最大で」）。W3C が書籍の基本版面について述べたもので、Web の本文幅にそのまま適用できるとは述べていない。WCAG の「40 if CJK」（S23）と同じ 40 字だが、根拠は別。9 pt は印刷物の本文の慣例値

### S03 W3C 日本語組版処理の要件 2.4.2 行長は文字サイズの整数倍

> Line length should be multiples of the character size

> For Japanese composition, all line lengths except that of the last line of the paragraph should, in principle, be the same.


- 媒体・日付: W3C Working Group Note, 2020-08-11（§2.4.2 Figure 33 の前後）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 行長を字数の整数倍にそろえる理由（行末・行頭のそろえを前提にするため）。和文の本文を「px で幅を決める」Web の流れとの差の根拠。CSS では `width` を `ch` や `em` の整数倍にする（本 skill の整理）

### S04 W3C 日本語組版処理の要件 3.1.7 行頭禁則

> In principle, no line should begin with closing brackets (cl-02) , hyphens (cl-03) , dividing punctuation marks (cl-04) , middle dots (cl-05) , full stops (cl-06) , commas (cl-07) , iteration marks (cl-09) , a prolonged sound mark (cl-10) , small kana (cl-11) or warichu closing brackets (cl-29) ( line-start prohibition rule ). Otherwise the line would have an odd appearance.

> Not a small number of books adopt a less strict set of rules which allow IDEOGRAPHIC ITERATION MARK "々" (one of the iteration marks (cl-09) ), prolonged sound mark (cl-10) and small kana (cl-11) to start a line.

> This is due to the fact that the line lengths are shorter in newspapers.

> In the layout of newspaper text, in addition to the symbols above, dividing punctuation marks (cl-04) ( QUESTION MARK "?" and EXCLAMATION MARK "!" ) are allowed to start a line.


- 媒体・日付: W3C Working Group Note, 2020-08-11（§3.1.7）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 行頭禁則の定義と、緩い運用（々・長音記号・小書き仮名を許す書籍）、新聞が短い行長のために ? と ! を許す点。禁則の「厳格さ」は媒体ごとに選ぶ設計事項で、CSS の `line-break: strict / normal / loose`（S17）に対応する

### S05 W3C 日本語組版処理の要件 3.1.7 禁則処理の定義（日本語）

> 行頭禁則 ， 行末禁則 ，分離（分割）禁止などの禁則を避けるために行われる処理のことを 禁則処理 という．


- 媒体・日付: W3C Working Group Note, 2020-08-11（§3.1.7、日本語側の本文）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 禁則処理の定義（日本語原文）。原文は句読点に全角コンマ・ピリオド（，．）を使う文書で、引用では原文のまま残している（公用文の読点の使い方は S29）

### S06 W3C 日本語組版処理の要件 2.5.1 版面からはみ出す要素（ぶら下げ組）

> ぶら下げ組 とよばれる処理をした場合は， 行頭禁則 の処理を必要とする 句点類（cl-06） 及び 読点類（cl-07） に限り， 行末 の版面の領域の外側に接して配置する

> なお，ぶら下げ組についてはJIS X 4051に規定されていないが，同規格の解説8.1）c）に説明がある．


- 媒体・日付: W3C Working Group Note, 2020-08-11（§2.5.1 の Note）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ぶら下げ組は句点・読点に限り行末の版面の外側に置く処理で、JIS X 4051 の本体には規定が無く、同規格の解説にあるとする。CSS の `hanging-punctuation: allow-end / force-end`（S14）の背景。ブラウザ実装は D01 の時点情報を参照

### S07 W3C 日本語組版処理の要件 3.2.2 横組の和欧文混植

> In horizontal writing mode the basic approach is to use proportional Western fonts

> Note that Western word space (cl-26) is a one third em space, in principle, except at line head, line head of warichu, line end and line end of warichu.

> As shown in Figure 91 , there are some examples of Western full-width fonts used in horizontal Japanese typesetting, this usage is not recommended, for cosmetic reasons.


- 媒体・日付: W3C Working Group Note, 2020-08-11（§3.2.2）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 横組みの和欧文混植は、プロポーショナルの欧字が基本で、欧文間隔（語間）は 1/3 em が原則（行頭・行末は 0）。全角の欧字は横組みでは使わない。和文と欧文の字面の間の空きは `text-autospace`（S13）の領域。語間の 1/3 em は和文中に置かれる欧文の語間で、欧文本文の語間の値とは別

### S08 W3C 日本語組版処理の要件 3.8.1 行の調整処理と「そろえ」

> In Japanese composition, there is no concept corresponding to the Western "ragged right (flush left)", "ragged left (flush right)", or "ragged center".

> In Japanese composition, especially common book composition, usually only "justification" is applied.

> Note that, in Western composition, "justification" is usually applied for only word spacing.

> Except for the end of the last line of a paragraph, it is necessary to set the head and end of each line at predicable, aligned positions.

> In Japanese composition, it is applied for not only Western word space (cl-26) but also in several other places as explained in following text.

> However, when the last line of a paragraph is a little bit longer than the line length, inter-character spacing reduction is applied for opening brackets (cl-01) , closing brackets (cl-02) and at other places, if possible.


- 媒体・日付: W3C Working Group Note, 2020-08-11（§3.8.1）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 欧文の ragged-right（左そろえ・右ガタガタ）に当たる概念は和文の書籍本文に無く、行頭と行末をそろえる（ジャスティファイ）のが原則で、調整は語間（欧文間隔）だけでなく他の複数の箇所でも行う。最終行が行長よりわずかに長いとき、括弧類（cl-01・cl-02）などの前後の空きを詰める処理が例に挙がる（最後の引用。日本語側の本文も、始め括弧類・終わり括弧類などの前後の空き量を詰める処理に触れる）。約物全般の前後で調整するとまでは、引用に書かれていない。WCAG 1.4.8 の「Text is not justified」（S23）と直接ぶつかる箇所で、直輸入の弊害の根拠。原文の誤植 `predicable` はそのまま引用

### S09 W3C 日本語組版処理の要件 3.5.1 段落の字下げ / 4.5.2 段落間

> The amount of spacing used for the indentation is, in principle, one em spacing using the character size in the paragraph.

> The space between paragraphs is usually same as line gap specified for the paragraphs.

> 段落 と段落の間は，特に指定がない場合は，その段落で指定されている行間を確保すればよい．


- 媒体・日付: W3C Working Group Note, 2020-08-11（§3.5.1、§4.5.2）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 段落頭は 1 字（1 em）下げが原則、段落間は通常、特に指定が無ければ行間と同じ（引用の日本語側の本文は「特に指定がない場合は」）。「字下げか段落間の空きか、どちらか一方」とする Butterick（S46）の欧文向け助言と、和文の書籍の既定（字下げ＋段落間は行間と同じ）の違いを示す根拠

### S10 W3C 日本語組版処理の要件 3.3.1 ルビ

> Ruby is a small-sized, supplementary text attached to a character or a group of characters in the main text.

> In such cases the line gap is not changed but is kept constant (see Figure 34 ).

> If these elements are likely to occur in text, the line gap established during the kihon-hanmen design needs to be of an adequate size to accommodate them.


- 媒体・日付: W3C Working Group Note, 2020-08-11（§3.3.1、§2.4.2 の行間の注）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ルビの定義と、ルビ・圏点などが入る文書では基本版面の設計段階で行間をその分大きく取る、行間は途中で変えない、という設計規則。Web でルビを使うなら `line-height` を先に決める（本 skill の整理）

### S11 W3C 日本語組版処理の要件 2.2 ページ設計の手順

> Generally, books use only one template for page format , whereas magazines often use several templates.


- 媒体・日付: W3C Working Group Note, 2020-08-11（§2.2.2）
- URL: https://www.w3.org/TR/2020/NOTE-jlreq-20200811/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 書籍は基本の組体裁が 1 パターン、雑誌は複数、という媒体差。「基本版面を先に設計し、そこから実ページを設計する」順序の根拠（§2.2 の段取り）
