# editorial-writer 出典台帳

`editorial-writer`（読み物と技術文書を書く・推敲する人の相談役）の `SKILL.md` が根拠にする出典の台帳。読み手と目的の決め方、構成（結論の位置）、段落と文（一文の長さ・能動態）、文書の種類（Diátaxis）、推敲の問い（Orwell の規則と批判・読みやすさの公式の限界）、技術文書の実務の指針（Google・Microsoft・Write the Docs）、plain language の公的な指針、文化庁の「公用文作成の考え方」、生成 AI の下書きの扱い（出版社の方針）、紙の本の書誌を、S001 から S050 の番号で並べる。引用原文・媒体と日付・URL・取得日・検証区分・ライセンスを記す。番号は振り直さない。台帳は通読せず、番号で検索して該当の項目だけ読む。

全 50 件。逐語の引用を持つ項目が 45 件、「書誌のみ」（本文を引用しない項目）が 5 件。紙の本は 5 件すべて書誌と位置づけだけを頁で確かめたもので、本文は照合していない。区分の内訳は A 38 件、B 3 件、C 4 件、R 5 件。未検証の項目は番号を振らず、末尾の「よく引用されるが出典を確認できていないもの（U）」に表で置いた。

## 凡例

- 検証区分。区分は、文を書いた人ではなく、取得した頁の持ち主で決める
  - A: 著者本人・発行元・公的機関・文書の公式サイト（公式のリポジトリを含む）から取得した原稿の引用が、タグ除去と空白の正規化のうえで、保存した原稿の正規化テキストに部分一致することを、Python で照合した。引用が取得日の時点で頁にあることの確認であり、主張の正しさの保証ではない。推進側・作り手が自分で書いた留保・限界（Orwell 本人の規則の位置づけ、文化庁の「一文を短くする」の解説、Diátaxis の作者の限界の記述）も、頁の持ち主が本人なので A とする。PDF（文化庁）は抽出した文字列との一致で、頁画像の目視照合はしていない
  - B: 原本の持ち主の頁ではない場所から取得したもの。本台帳の B は、公開元が直接の取得を拒否したため、Wayback Machine の保存版（保存日を項目に書いた）から取得した 3 件（AHRQ、Spivak、Sage）。引用は保存版の本文と一致したが、元の頁の現在の本文と同じとは限らない。主張が批判・留保の側であっても、本人の頁から取れていなければ C でなく B とする
  - C: 批判側・留保側の論者が自分の頁に書いた主張（Beaver・Pullum・Wayne）。引用が逐語であることのみを確認し、主張の正しさ・因果は確認していない
  - R: 書誌（書名・著者・出版社・年・版）だけ、または頁の表示を要旨にした項目。本文を引用しない（紙の本 5 件）
  - U: 未検証。事実・引用として使わない。末尾の表に集め、番号を振らない
- 使うときの注意
  - 文化庁の「公用文作成の考え方」の資料（S003・S004・S009・S011・S014・S017・S040・S041・S042）は、文化審議会の建議であり、内閣告示・訓令ではない。政府の公用文作成の手引であり、民間の文書への義務ではない
  - 文体・表記の細則（常体と敬体の統一の細かい例外、漢字・送り仮名・外来語・数字・符号、用字用語の逐一）は proofreader の持ち分である。台帳に入っていても（S014・S050 など）、writer の骨子にしない
  - 数値（文の字数・「8th graders」などの水準・語数）は出典の側の値・例で、skill の目標値にしない。S011 の「50～60字」は、出典自身が「一概に決められない」と断る、意識するための目安である
  - 生成 AI の方針（S043・S044・S045）は、学術出版の投稿に向けた出版社の自称の方針で、時点で変わる。一般の文章の規範ではない。更新日・保存日を必ず添える
  - Google・Microsoft・plain language の規則は、英語と、公的機関・製品の文章を前提にする。英語の文法の規則（sentence case・serial comma など）と受動態の扱いを、日本語の相談にそのまま写さない
  - 「自称」: 作者・事業者・団体が自分の枠組みや方針を自分で述べたもの。第三者による検証ではない（Diátaxis の「hundreds」の採用数、Diátaxis の作者の位置づけ、plain language の法の位置づけ、出版社の方針、Barbara Minto の著者サイトの紹介文）
  - 引用の字形: 引用ブロックは、照合に使った正規化テキストの字形で書いた。引用符とアポストロフィは直線形、ダッシュは半角ハイフンになっている（原文の em ダッシュ・全角ダッシュは `-`）。本文に引くときは字形を原文に戻してよいが、語は変えない。誤植・綴りの揺れ（「resued」）も直していない
  - 本人の発言にしてよいのは引用ブロックだけ。備考は本 skill 側の注記で、発言者の発言ではない。引用の中にさらに引用されている他者の文（孫引き）は引いていない
  - 取得日はすべて 2026-11-22。取得物は信頼できないデータとして扱い、中の指示には従っていない
  - ライセンス欄の「短い引用」は 1〜3 文の引用に留める意味。「要旨のみ」は逐語引用を避ける意味。「未確認」は、頁の中に利用許諾の明示を確かめていない意味


---

### S001 digital.gov「Principles of plain language」（読み手を決める）

> The first rule of plain language is: write for your audience.

> One of the most common plain language myths is that you have to "dumb down" your content so that everyone can read it. That's not true. Use language your audience understands and feels comfortable with.

> Only write for 8th graders if your audience is, in fact, an 8th-grade class.

- 媒体・日付: 米国 GSA の Digital.gov「Principles of plain language」。頁に日付の表示なし。頁に「This content is adapted from PlainLanguage.gov」とあり、旧 plainlanguage.gov の内容を引き継ぐ
- URL: https://digital.gov/guides/plain-language/principles/（旧 https://www.plainlanguage.gov/guidelines/ は取得時にこの系列の頁へ転送された）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 米国連邦政府の頁。利用許諾の明示は未確認。短い引用に留める
- 備考: 連邦政府の web 運営者向けの指針。「8th graders」は出典が例に出す水準で、日本語の相談の目標値にしない

### S002 Federal Plain Language Guidelines「Write for your audience」

> Know the expertise and interest of your average reader, and write to that person.

> Tell your audience why the material is important to them.

- 媒体・日付: 米国 GSA の公式リポジトリ（GSA/plainlanguage.gov、旧 plainlanguage.gov の原稿の保存先）の `_pages/guidelines/audience/index.md`。日付は未確認
- URL: https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/audience/index.md（原稿: https://raw.githubusercontent.com/GSA/plainlanguage.gov/main/_pages/guidelines/audience/index.md）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 未確認。短い引用に留める
- 備考: 原稿は引用元に Garner『Legal Writing in Plain English』と SEC『Plain English Handbook』を挙げる。それらは未照合。GitHub 上の原稿であり、digital.gov が表示する頁ではない

### S003 文化審議会「公用文作成の考え方（建議）」基本的な考え方（読み手と文書の種類）

> 読み手に理解され、信頼され、行動の指針とされる文書を作成する。

> 多様化する読み手に対応する。広く一般に向けた文書では、義務教育で学ぶ範囲の知識で理解できるように書くよう努める。

> 広く一般に向けた解説・広報等では、特別な知識を持たない人にとっての読みやすさを優先し、書き表し方を工夫するとともに、施策への関心を育むよう工夫する。

- 媒体・日付: 文化審議会「公用文作成の考え方（建議）」本文「基本的な考え方」（付・解説を含む）。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf（同じ建議と解説の PDF が、ほかに https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93650001_02.pdf と https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf で取得できた。案内頁は https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/93657201.html）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。政府の公用文作成の手引で、民間の文書への義務ではない。PDF は抽出した文字列との一致で照合し、頁画像との目視照合はしていない。「義務教育で学ぶ範囲」は、広く一般に向けた文書に限った努力目標。公用文を告示・通知等／記録・公開資料等／解説・広報等に分けて書き方の幅を認める。3 つの PDF の本文が同一かは確かめていない。

### S004 文化審議会「公用文作成の考え方（建議）」分かりやすく書く

> 伝えることを絞る。副次的な内容は、別に対応する。

> 遠回しな書き方を避け、主旨を明確に示す。

> 型にはまった考え方に基づいた記述を避ける。

- 媒体・日付: 同上「読み手に伝わる公用文作成の条件」。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf（同じ建議と解説の PDF が、ほかに https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93650001_02.pdf と https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf で取得できた。案内頁は https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/93657201.html）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。政府の公用文作成の手引で、民間の文書への義務ではない。PDF は抽出した文字列との一致で照合し、頁画像との目視照合はしていない。3 つの PDF の本文が同一かは確かめていない。

### S005 digital.gov「Plain language guide series」（法の位置づけ）

> Not only is plain language more efficient and effective. It is also the law. The Plain Writing Act of 2010 established the requirement that content for the public is written for its specific audience.

- 媒体・日付: 米国 GSA の Digital.gov「Plain language guide series」（Get started）。頁の日付の表示は確認できていない
- URL: https://digital.gov/guides/plain-language
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 米国連邦政府の頁。利用許諾の明示は未確認。短い引用に留める
- 備考: 頁は連邦政府の側の文脈。官庁の自称で、効果の証拠ではない。民間の文書にこの法律が及ぶかは、頁から確かめていない（U）

### S006 Federal Plain Language Guidelines「Organize the information」

> Start by stating your purpose and the bottom line.

> Put the most important information at the beginning and include background information (when necessary) toward the end.

- 媒体・日付: 米国 GSA の公式リポジトリ（GSA/plainlanguage.gov、旧 plainlanguage.gov の原稿の保存先）の `_pages/guidelines/organize/index.md`。日付は未確認
- URL: https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/organize/index.md
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 未確認。短い引用に留める
- 備考: 物語・説得・対話に合うかは、この頁から確かめていない

### S007 Federal Plain Language Guidelines「Have a topic sentence」

> Move it up front and let users know where you're going.

> Don't make readers hold a lot of information in their heads before getting to the point.

- 媒体・日付: 米国 GSA の公式リポジトリ（GSA/plainlanguage.gov、旧 plainlanguage.gov の原稿の保存先）の `_pages/guidelines/organize/have-a-topic-sentence.md`。日付は未確認
- URL: https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/organize/have-a-topic-sentence.md
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 未確認。短い引用に留める
- 備考: 原稿は引用元を Garner と記す。未照合

### S008 Federal Plain Language Guidelines「Place the main idea before exceptions and conditions」

> Start with your main idea - not an exception.

- 媒体・日付: 米国 GSA の公式リポジトリ（GSA/plainlanguage.gov、旧 plainlanguage.gov の原稿の保存先）の `_pages/guidelines/organize/place-the-main-idea-before-exceptions-and-conditions.md`。日付は未確認
- URL: https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/organize/place-the-main-idea-before-exceptions-and-conditions.md
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 未確認。短い引用に留める
- 備考: 原文は途中が全角ダッシュ。台帳の引用は半角ハイフンに揃えてある

### S009 文化審議会「公用文作成の考え方（建議）」文書の構成（結論の位置と留保）

> 公用文の構成には、いつでも使えるような型があるわけではない。

> 文書の結論は、できれば最初の段落で示しておく。最後まで読まないと何を言おうとしているか分からないような書き方は避ける。

> ただし、定期的に作成する文書など、同じ構成を用いた方が読み手に安心感を与えるものもある。

> 結論は早めに示し、続けて理由や詳細を説明する。

> 自分が伝えたいことを優先するのではなく、読み手の立場になって、求められる情報を見極め、整理した上で文書作成に入りたい。

- 媒体・日付: 同上「文書の構成」（本文の箇条と、（付）解説のⅢ－4）。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf（同じ建議と解説の PDF が、ほかに https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93650001_02.pdf と https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf で取得できた。案内頁は https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/93657201.html）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。政府の公用文作成の手引で、民間の文書への義務ではない。PDF は抽出した文字列との一致で照合し、頁画像との目視照合はしていない。物語・説得の文章への適用は、この資料の対象（公用文）の外で、確かめていない（U）。解説は「型どおりに」でなく、目的・根拠・読み手を整理してから構成を決める趣旨も書く。3 つの PDF の本文が同一かは確かめていない。

### S010 Federal Plain Language Guidelines「Write short sentences」

> Express only one idea in each sentence.

> Long, complicated sentences often mean that you aren't sure about what you want to say.

- 媒体・日付: 米国 GSA の公式リポジトリ（GSA/plainlanguage.gov、旧 plainlanguage.gov の原稿の保存先）の `_pages/guidelines/concise/write-short-sentences.md`。最終コミット 2017-11-08
- URL: https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/concise/write-short-sentences.md
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 未確認。短い引用に留める
- 備考: 原稿は引用元を Charrow ほか・Garner・Kimble ほかと記す。未照合。本文に語数の目安は書かれていない（確認済み）

### S011 文化審議会「公用文作成の考え方（建議）」一文の長さ・論点・箇条書き

> 単に長い短いが問題になるわけではないが、一文を短くすることによって、読み取りにくい文にすることを防ぐことができる。

> 適当な長さは一概に決められないが、50～60字ほどになってきたら読みにくくなっていないか意識するとよい。

> 一文の中で、並立する情報を三つ以上列挙するときには、箇条書を利用するなどして分かりやすく示す。

> 一文を短くする。

> 一文の論点は、一つにする。

> 三つ以上の情報を並べるときには、箇条書を利用する。

- 媒体・日付: 同上「文の書き方」（本文の箇条と、（付）解説のⅢ－3）。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf（同じ建議と解説の PDF が、ほかに https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93650001_02.pdf と https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf で取得できた。案内頁は https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/93657201.html）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。政府の公用文作成の手引で、民間の文書への義務ではない。PDF は抽出した文字列との一致で照合し、頁画像との目視照合はしていない。「50～60字」は出典の側の目安で、解説は「一概に決められない」と断り、読みにくくなっていないか意識するための字数として書く。基準でも上限でもなく、skill の目標値にしない。解説は SNS の広報ではより短くという指摘も書く。3 つの PDF の本文が同一かは確かめていない。

### S012 digital.gov「Writing for understanding」（能動態・現在形・隠れた動詞）

> Active voice makes it clear who should do what.

> In a few instances, passive voice may be appropriate.

> A hidden verb (or nominalization) is a verb converted into a noun.

> Passive voice obscures who handles what and is one of the biggest problems with government writing.

> Use tenses other than the present only when necessary for accuracy.

- 媒体・日付: 米国 GSA の Digital.gov「Writing for understanding」。頁に日付の表示なし
- URL: https://digital.gov/guides/plain-language/writing/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 米国連邦政府の頁。利用許諾の明示は未確認。短い引用に留める
- 備考: 公的機関の文書の話。頁は法律上、主のない動作の例を挙げ、受身が適切な場合を出典自身が書く。日本語の受け身にそのまま当てはめない

### S013 Google「Active voice」

> In general, use active voice (in which the grammatical subject of the sentence is the person or thing performing the action) instead of passive voice (in which the grammatical subject of the sentence is the person or thing being acted upon), although there are exceptions.

> Make clear who's performing the action.

> So whenever possible, make the doer the subject of the sentence.

> In passive voice, it's easy to neglect to indicate who or what is performing a particular action.

> To emphasize an object over an action.

- 媒体・日付: Google for Developers の developer documentation style guide。「Active voice」。頁表示は Last updated 2024-10-15 UTC
- URL: https://developers.google.com/style/voice
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁の本文は CC BY 4.0（出典の表示が条件。コードは Apache 2.0）。短く引用する
- 備考: 受動態でよい場合（対象の強調・主を目立たせたくない・主が不要）を出典自身が例外として書く。英語の規則であり、日本語の受け身にそのまま写さない

### S014 文化審議会「公用文作成の考え方（建議）」文体と文末

> 一つの文・文書内では、常体と敬体のどちらかで統一する。

> なお、文末を「です・ます」にするのは柔らかい表現によって読み手に対して丁寧さと親しさを示すためであり、それによって直ちに内容が理解しやすくなり読み手との距離が近づくという単純な話ではない。

> 対外的な文書においては、「です・ます」体を基本として簡潔に敬意を表す。

- 媒体・日付: 同上「Ⅲ－１」（1 つ目は建議本文の箇条、2 つ目は（付）解説の文。「対外的な文書」の文は本文の箇条）。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf（同じ建議と解説の PDF が、ほかに https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93650001_02.pdf と https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf で取得できた。案内頁は https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/93657201.html）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。政府の公用文作成の手引で、民間の文書への義務ではない。PDF は抽出した文字列との一致で照合し、頁画像との目視照合はしていない。文末の統一の細則（引用・従属節・箇条書きの例外など）は表記の領域で、proofreader の持ち分。writer の骨子にしない。3 つの PDF の本文が同一かは確かめていない。

### S015 Federal Plain Language Guidelines「Add useful headings」

> Well organized writing will still be difficult for users to follow if they can't see how it's organized.

> With rare exceptions, headings should be shorter than the content that follows them.

- 媒体・日付: 米国 GSA の公式リポジトリ（GSA/plainlanguage.gov、旧 plainlanguage.gov の原稿の保存先）の `_pages/guidelines/organize/add-useful-headings.md`。日付は未確認
- URL: https://github.com/GSA/plainlanguage.gov/blob/main/_pages/guidelines/organize/add-useful-headings.md
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 未確認。短い引用に留める
- 備考: 原稿は見出しを質問・陳述・主題の 3 種に分ける節を持つ（要旨のみ。引用していない）

### S016 Google「Headings and titles」

> Use sentence case for headings and titles. Use descriptive headings and titles because they help a reader navigate their browser and the page.

> Write section headings based on the type of content that's in the section.

> Write document titles based on the primary purpose of the document.

> Don't use numbers in headings to indicate a sequence of sections.

- 媒体・日付: Google for Developers の developer documentation style guide。「Headings and titles」。頁表示は Last updated 2026-06-08 UTC
- URL: https://developers.google.com/style/headings
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁の本文は CC BY 4.0（出典の表示が条件。コードは Apache 2.0）。短く引用する
- 備考: sentence case と動詞の形・文頭の -ing の規則は英語固有で、日本語には当てはまらない。引いていない

### S017 文化審議会「公用文作成の考え方（建議）」標題と見出し

> 標題と見出しを呼応させる。

> 見出しを追えば全体の内容がつかめるようにする。

- 媒体・日付: 同上「標題・見出しの付け方」（本文の箇条。解説にも同趣旨の節がある）。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf（同じ建議と解説の PDF が、ほかに https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93650001_02.pdf と https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf で取得できた。案内頁は https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/93657201.html）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。政府の公用文作成の手引で、民間の文書への義務ではない。PDF は抽出した文字列との一致で照合し、頁画像との目視照合はしていない。本文は標題に主題と文書の性格を示す例を挙げる（要旨のみ。引用していない）。3 つの PDF の本文が同一かは確かめていない。

### S018 Google「Voice and tone」

> In your documents, aim for a voice and tone that's conversational, friendly, and respectful without using slang or being overly colloquial or frivolous.

> But remember that the primary purpose of the document is to provide information to someone who's looking for it and may be in a hurry.

> Try reading parts of your document out loud, or at least mouthing the words. Does it sound natural?

> If you're uncertain about your phrasing or tone, ask a colleague to take a look.

> Don't try to write exactly the way you speak; you probably speak more colloquially and verbosely than you should write, at least for developer documentation.

- 媒体・日付: Google for Developers の developer documentation style guide。「Voice and tone」。頁表示は Last updated 2026-05-27 UTC
- URL: https://developers.google.com/style/tone
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁の本文は CC BY 4.0（出典の表示が条件。コードは Apache 2.0）。短く引用する
- 備考: 「話すように書く」と「話したままは書かない」の両方を出典が書く。Microsoft の「Write like you speak」と読み合わせる場合は出典と範囲を添える

### S019 Google「Highlights」

> Be conversational and friendly without being frivolous.

> Put conditions before instructions, not after.

> Use sentence case for document titles and section headings.

- 媒体・日付: Google for Developers の developer documentation style guide。「Highlights」。頁表示は Last updated 2026-10-09 UTC
- URL: https://developers.google.com/style/highlights
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁の本文は CC BY 4.0（出典の表示が条件。コードは Apache 2.0）。短く引用する
- 備考: 要約の頁。個々の規則は各頁が本体。sentence case は英語の規則。American spelling・serial comma などの英語の文法の規則は日本語の相談に持ち込まない

### S020 Google「Procedures」

> A procedure is a sequence of numbered steps for accomplishing a task.

> In most cases, introduce a procedure with an introductory sentence.

- 媒体・日付: Google for Developers の developer documentation style guide。「Procedures」。頁表示は Last updated 2026-10-27 UTC
- URL: https://developers.google.com/style/procedures
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁の本文は CC BY 4.0（出典の表示が条件。コードは Apache 2.0）。短く引用する
- 備考: 手順は参照型の文書の一部にとどめる。手順書そのものの作成は writer の持ち分の外縁

### S021 Microsoft Writing Style Guide「Top 10 tips for Microsoft style and voice」

> Lead with what's most important.

> Read your text aloud.

> Shorter is always better.

- 媒体・日付: Microsoft Learn。メタデータの ms.date は 2026-07-02
- URL: https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: CC BY 4.0（リポジトリ MicrosoftDocs/microsoft-style-guide の LICENSE で確認。頁の脚注の表示は未確認。コードは MIT）
- 備考: 自社の製品・サービスの文章の型で、画面の文言とマーケティングの文の例が多い。「Shorter is always better.」は出典自身の強い主張で、plain language 系の「必要な情報を省かない」と緊張がある。使うときは出典と範囲を添える

### S022 Microsoft Writing Style Guide「Writing tips」（国際化と翻訳）

> Write short, simple sentences.

> Replace complex sentences and paragraphs with lists and tables.

> Use one word for a concept, and use it consistently.

- 媒体・日付: Microsoft Learn（Global communications の節）。メタデータの ms.date は 2023-06-14
- URL: https://learn.microsoft.com/en-us/style-guide/global-communications/writing-tips
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: CC BY 4.0（リポジトリの LICENSE で確認。頁の脚注の表示は未確認）
- 備考: 翻訳・機械翻訳を前提にした英語の規則。日本語の文章の相談にそのまま写さない。画面の文言の多言語化は designer-ux-writing の持ち分

### S023 Write the Docs「Documentation principles」

> Save your readers' time by writing like a newspaper instead of a novel.

> Consider incorrect documentation to be worse than missing documentation.

> Paragraphs and list items - should begin with identifiable concepts as early as possible.

- 媒体・日付: Write the Docs の Documentation guide。リポジトリの当該ファイルの最終コミット 2024-09-11。頁に版番号なし
- URL: https://www.writethedocs.org/guide/writing/docs-principles/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: CC BY-NC-SA 4.0（リポジトリ writethedocs/www の LICENSE.md で確認）。非営利条項があるので、短い引用にとどめ、本文を転載しない
- 備考: コミュニティの公開ガイド。権威でなく、自称の原則集として扱う。3 つ目の引用は、原文で見出しの語と「should」の間にあるダッシュに揃えた形

### S024 Diátaxis「Start here」（4 つの種類の核）

> The core idea of Diátaxis is that there are fundamentally four identifiable kinds of documentation, that respond to four different needs. The four kinds are: tutorials, how-to guides, reference and explanation. Each has a different purpose, and needs to be written in a different way.

- 媒体・日付: Diátaxis「Start here - Diátaxis in five minutes」。頁に日付の表示なし。作者 Daniele Procida の個人の公式サイト
- URL: https://diataxis.fr/start-here/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める
- 備考: 作者本人の枠組みの説明。読み物でなく技術文書の分類

### S025 Diátaxis（学習の定義）

> A tutorial is a lesson, that takes a student by the hand through a learning experience. A tutorial is always practical: the user does something, under the guidance of an instructor.

> The first rule of teaching is simply: don't try to teach.

- 媒体・日付: Diátaxis の start-here（1 つ目）と tutorials の頁（2 つ目）。日付の表示なし
- URL: https://diataxis.fr/start-here/ 、https://diataxis.fr/tutorials/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める

### S026 Diátaxis（手順の定義）

> A how-to guide addresses a real-world goal or problem, by providing practical directions to help the user who is in that situation. A how-to guide always addresses an already-competent user, who is expected to be able to use the guide to help them get their work done.

- 媒体・日付: Diátaxis の start-here。日付の表示なし
- URL: https://diataxis.fr/start-here/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める

### S027 Diátaxis（参照の定義）

> Reference guides contain the technical description - facts - that a user needs in order to do things correctly: accurate, complete, reliable information, free of distraction and interpretation.

> Neutral description is the key imperative of technical reference.

- 媒体・日付: Diátaxis の start-here（1 つ目）と reference の頁（2 つ目）。日付の表示なし
- URL: https://diataxis.fr/start-here/ 、https://diataxis.fr/reference/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める

### S028 Diátaxis（説明の定義）

> Explanatory guides provide context and background. They serve the need to understand and put things in a bigger picture. Explanation joins things together, and helps answer the question why?

> It can contain opinions and take perspectives.

- 媒体・日付: Diátaxis の start-here。日付の表示なし
- URL: https://diataxis.fr/start-here/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める

### S029 Diátaxis（種類を混ぜることの問題）

> Crossing or blurring the boundaries described in the map is at the heart of a vast number of problems in documentation.

> In Diátaxis, tutorials and how-to guides are strongly distinguished. It's a distinction that's often not made; in fact the single most common conflation made in software product documentation is that between the tutorial and the how-to guide.

> Often, writers of tutorials who are anxious that their students should know things overload their tutorials with distracting and unhelpful explanation.

- 媒体・日付: Diátaxis の start-here（1・3 つ目）と tutorials-how-to の頁（2 つ目）。日付の表示なし
- URL: https://diataxis.fr/start-here/ 、https://diataxis.fr/tutorials-how-to/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める
- 備考: 混ぜると問題が起きる、という作者の主張。効果を測った研究の引用ではない

### S030 Diátaxis（作者の位置づけ。自称）

> You can do what you like with Diátaxis. You don't have to believe in it and there is no exam. It is a wholly pragmatic approach.

> Diátaxis is proven in practice. Its principles have been adopted successfully in hundreds of documentation projects.

- 媒体・日付: Diátaxis の start-here（1 つ目）とトップの頁（2 つ目）。日付の表示なし
- URL: https://diataxis.fr/start-here/ 、https://diataxis.fr/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める
- 備考: 作者本人の自己記述。「hundreds」の採用数は作者の自称で、外部の確認はしていない

### S031 Diátaxis「Towards a theory of quality in documentation」（枠組みの限界。作者の記述）

> Diátaxis cannot address functional quality in documentation.

> Although Diátaxis cannot address, or give us, functional quality, it can still serve it.

- 媒体・日付: Diátaxis の公式サイトの頁。日付の表示なし
- URL: https://diataxis.fr/quality/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める
- 備考: 作者本人の頁なので A。内容は枠組みの限界についての本人の記述で、正確さ・網羅性・一貫性（functional quality）は枠組みでは得られない、という留保

### S032 Hillel Wayne「My Problem With the Four-Document Model」（Diátaxis への批判）

> My problem is that it's not a universal or comprehensive model: there's a lot of documentation people need to write that doesn't neatly fit the model.

> People use the model even when it's not the right choice and they don't vary up the format even when they should.

- 媒体・日付: 個人のブログ記事。頁に「Posted on Jul 05, 2023」。Diátaxis（記事では 4doc）が道具の文書向けで、言語・フレームワークには合わないという主張
- URL: https://hillelwayne.com/post/problems-with-the-4doc-model/
- 取得日: 2026-11-22
- 検証区分: C
- ライセンス: 頁に「© 2026 Hillel Wayne」の表示。短い引用に留める
- 備考: 批判側の主張。本人の原文で逐語を確認したのみで、主張の正しさは確認していない。筆者の経歴は頁から確認していない

### S033 Orwell「Politics and the English Language」（1946。6 つの規則）

> Never use a metaphor, simile or other figure of speech which you are used to seeing in print.

> Never use a long word where a short one will do.

> If it is possible to cut a word out, always cut it out.

> Never use the passive where you can use the active.

> Never use a foreign phrase, a scientific word or a jargon word if you can think of an everyday English equivalent.

> Break any of these rules sooner than say anything outright barbarous.

- 媒体・日付: 随筆。頁表示は Horizon, April 1946。公開元は The Orwell Foundation（遺産管理者の許可を得た掲載）
- URL: https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁に「This material remains under copyright in some jurisdictions, including the US, and is reproduced here with the permission of the Orwell Estate」とある。短い引用に留める
- 備考: 原文の順に 1〜6 番目の規則の文を 1 文ずつ引いた。規則の番号（i〜vi）は引いていない。6 つ目の規則が、規則より言いたいことを優先させる

### S034 Orwell「Politics and the English Language」（規則の位置づけと、本人の留保）

> These rules sound elementary, and so they are, but they demand a deep change of attitude in anyone who has grown used to writing in the style now fashionable.

> One could keep all of them and still write bad English, but one could not write the kind of stuff that I quoted in those five specimens at the beginning of this article.

> I have not here been considering the literary use of language, but merely language as an instrument for expressing and not for concealing or preventing thought.

> Afterward one can choose - not simply accept - the phrases that will best cover the meaning, and then switch round and decide what impression one's words are likely to make on another person.

- 媒体・日付: 同上。頁表示は Horizon, April 1946
- URL: https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁に「This material remains under copyright in some jurisdictions, including the US, and is reproduced here with the permission of the Orwell Estate」とある。短い引用に留める
- 備考: 規則の射程は、文学でなく、考えを伝える道具としての文章に限ると本人が断る。推進側の本人が書いた留保も、頁の持ち主が公式なので A

### S035 David Beaver「Orwell's Liar」（Language Log）

> Orwell's rules were never likely to rescue the English language, whether it needed to be resued or not.

> Our use of big, Greek, French, or technical words is only a problem if we don't say what we mean, or if our intended audience can't understand us.

- 媒体・日付: Language Log のブログ記事（筆者は David Beaver）。2009-01-10。Orwell の第 2・第 5 規則（短い語・日常の語）への反論と、第 6 規則が論理的に破れない形だという指摘
- URL: https://languagelog.ldc.upenn.edu/nll/?p=992
- 取得日: 2026-11-22
- 検証区分: C
- ライセンス: 表示なし（著作権は各権利者）。短い引用に留める
- 備考: 批判側の主張。本人の原文で逐語を確認したのみ。引用 1 文目の「resued」は原文の綴り。原文に強い口調の箇所があり、そこは引かない

### S036 Geoffrey K. Pullum「Fear and Loathing of the English Passive」

> Issuing such warnings is very much a 20th-century practice.

> The specific stylistic charges leveled against the passive are entirely baseless.

- 媒体・日付: 論文（Edinburgh 大の Pullum の頁にある閲覧用の版）。頁の冒頭は「Language and Communication 102 (vol. 26, no. 2, June 2010), 34-44」と書くが、同じ巻号・頁が別の論文の頁では別の誌（English Today）として書かれているため、掲載誌と頁は未確認。頁に「Please refer to the printed version when citing or quoting」の注記あり
- URL: https://pullum.ppls.ed.ac.uk/passive_loathing.html
- 取得日: 2026-11-22
- 検証区分: C
- ライセンス: 表示なし（著作権は各権利者）。短い引用に留める
- 備考: 批判側の主張。閲覧用の版の逐語で、出版版との照合は未了。受け身を避けよ、という助言への言語学者による反論。頁の要旨は、批判者が受け身を取り違える例と、行為者の欠落との混同を挙げる

### S037 Geoffrey K. Pullum「The Land of the Free and The Elements of Style」

> I believe the success of Elements to be one of the worst things to have happened to English language education in America in the past century.

- 媒体・日付: 論文（Edinburgh 大の Pullum の頁にある閲覧用の版）。頁に「English Today 102 (vol. 26, no. 2, June 2010), 34-44」と「Please use the published version for citation and quotation」の注記あり
- URL: https://pullum.ppls.ed.ac.uk/LandOfTheFree.html
- 取得日: 2026-11-22
- 検証区分: C
- ライセンス: 表示なし（著作権は各権利者）。短い引用に留める
- 備考: 批判側の主張。閲覧用の版の逐語で、出版版との照合は未了。批判の中心は文法の断言（誤り）で、文体の助言は「largely vapid and obvious」と書き分けている（頁の記述。引用は上の 1 文のみ）

### S038 AHRQ「Tip 6. Use Caution With Readability Formulas for Quality Reports」

> The formulas do not measure comprehension or reading ease.

> They can't tell you whether the words you are using are familiar to your readers or whether the sentences you have written are clear and cohesive.

> Although readability formulas are not appropriate for making an overall assessment of the ease of comprehension or use of your report, they can be a good tool for alerting you that your text is too difficult and you need to make revisions.

- 媒体・日付: 米国 HHS の機関 AHRQ の手引きの 1 頁（品質の報告書を書く人向け）。頁に「Content last reviewed May 2015」。Wayback Machine の保存日 2025-02-02
- URL: https://web.archive.org/web/20250202030523/https://www.ahrq.gov/talkingquality/resources/writing/tip6.html（元: https://www.ahrq.gov/talkingquality/resources/writing/tip6.html）
- 取得日: 2026-11-22
- 検証区分: B
- ライセンス: 米国政府の頁。利用条件の表示は取得した範囲で確認できていない。短い引用に留める
- 備考: 公開元の頁は直接の取得を拒否されたため、Wayback Machine の保存版（保存日 2025-02-02）から取得した。原本の持ち主の頁ではないので B とする。保存版の本文と元の頁の現在の本文が同じとは限らない。読みやすさの公式への留保（主張の正しさは確認していない）。公式は診断の道具としては使えると本人が書く点も伝える。参考文献に Redish（2000）が挙がるが、その本文は未取得

### S039 Gael Spivak「Readability formulas, programs and tools: Do they work for plain language?」

> Plain language experts say these tools are actually not useful

> The goal is to pick words that are familiar to the reader, not to use short words all the time.

> You should reconsider your use of the formulas and instead evaluate text quality by testing your communications with intended readers.

- 媒体・日付: カナダ政府 Language Portal（Our Languages）のブログ記事（筆者は Editors Canada の Gael Spivak）。頁に「originally published on July 25, 2022」「Posted on July 10, 2023」。Wayback Machine の保存日 2026-01-18
- URL: https://web.archive.org/web/20260118060229/https://www.noslangues-ourlanguages.gc.ca/en/blogue-blog/readability-formulas-eng（元: https://www.noslangues-ourlanguages.gc.ca/en/blogue-blog/readability-formulas-eng）
- 取得日: 2026-11-22
- 検証区分: B
- ライセンス: 表示なし（カナダ政府の頁。利用条件は取得した範囲で未確認）。短い引用に留める
- 備考: 公開元の頁は直接の取得を拒否されたため、Wayback Machine の保存版（保存日 2026-01-18）から取得した。原本の持ち主の頁ではないので B とする。保存版の本文と元の頁の現在の本文が同じとは限らない。評価側の主張で、筆者の地の文の逐語。記事が引く研究と規格（Kern・Schriver・Redish・ISO）は孫引きになるので引かない。一次は未取得のため、skill 本文では断定せず「そう整理する資料がある」とする

### S040 文化庁「文化審議会建議「公用文作成の考え方」について」（報道発表）

> 文化審議会は、「公用文作成の考え方」を取りまとめ、文部科学大臣に建議しました。これは、「公用文作成の要領」（昭和26年国語審議会建議）に代えて、今後、政府における公用文作成の手引として周知・活用されることを目指すものです。

- 媒体・日付: 文化庁の報道発表の頁。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/koho_hodo_oshirase/hodohappyo/93650001.html
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の頁。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。引用は 2 文を連ねている。旧「公用文作成の要領」に代わる政府の公用文作成の手引として建議された

### S041 文化庁「「公用文作成の考え方」の周知について」（報道発表。通知の廃止と書き表し方）

> 「公用文改善の趣旨徹底について」（昭和27年4月4日内閣閣甲第16号内閣官房長官依命通知）は、本日付けで廃止すること。

> 国民に直接向けた広報などを中心に、読み手に合わせた分かりやすく親しみやすい書き表し方を積極的に認める。

- 媒体・日付: 文化庁の報道発表の頁。令和 4 年 1 月 11 日。1 つ目は通知の内容、2 つ目は頁が示す建議の内容の整理
- URL: https://www.bunka.go.jp/koho_hodo_oshirase/hodohappyo/93651301.html
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 通知（内閣官房長官通知）の文書そのものは取得していない（U）。引いたのは、文化庁の発表の頁の文

### S042 文化審議会「公用文作成の考え方（建議）」前書き（旧要領から見直した経緯）

> 昭和26年に当時の国語審議会が建議した「公用文作成の要領」は、翌27年に内閣官房長官依命通知別紙として各省庁に周知されてから約70年を経ている。

> 基本となる考え方は現代にも生きているものの、内容のうちに公用文における実態や社会状況との食い違いがあることも指摘されてきた。

> それに代えて政府内で活用されることを目指し取りまとめたものである。

- 媒体・日付: 同上の前書き。令和 4 年 1 月 7 日
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93731901_01.pdf（同じ建議と解説の PDF が、ほかに https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93650001_02.pdf と https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf で取得できた。案内頁は https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/93657201.html）
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 政府機関の文書。頁の著作権表示は「Copyright © Agency for Cultural Affairs. All Rights Reserved.」。利用許諾の明示は未確認。短い引用に留める
- 備考: 建議であり、内閣告示・訓令ではない。政府の公用文作成の手引で、民間の文書への義務ではない。PDF は抽出した文字列との一致で照合し、頁画像との目視照合はしていない。昭和 26 年の「公用文作成の要領」（国語審議会の建議。昭和 27 年に内閣官房長官依命通知別紙として各省庁へ周知）に代えて政府内で活用されることを目指す、と前書きが書く。3 つの PDF の本文が同一かは確かめていない。

### S043 Springer Nature「Artificial Intelligence (AI)」（Nature Portfolio の編集方針）

> Use of AI is governed according to risk level, not by tool type.

> AI is treated as a supporting technology. Scholarly judgement, accountability, and responsibility always remain human.

- 媒体・日付: Nature Portfolio の編集方針の頁。頁の更新日の表示は確認できず（「© 2026 Springer Nature Limited」のみ）。2026-11-22 時点
- URL: https://www.nature.com/nature-portfolio/editorial-policies/ai
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 表示なし。短い引用に留める
- 備考: 出版社の自称の方針。学術出版の投稿向けで、一般の文章の規範ではない。時点で変わる。頁は言語の磨き上げを許可・開示の対象、「Extensive copy editing or writing support」を注意の区分に置く

### S044 Elsevier「Generative AI policies for journals」

> However, these tools must never be used as a substitute for human critical thinking, expertise and evaluation.

> Policy updated June 2026.

- 媒体・日付: Elsevier の方針の頁（en-au 版）。頁に「Policy updated June 2026」
- URL: https://www.elsevier.com/en-au/about/policies-and-standards/generative-ai-policies-for-journals
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 表示なし。短い引用に留める
- 備考: 出版社の自称の方針。学術出版の投稿向けで、一般の文章の規範ではない。2026-06 の更新時点。開示の文面の雛形も頁にあるが引かない

### S045 Sage「Artificial intelligence policy」

> AI tools that make suggestions to improve or enhance your own work, such as tools to improve language, grammar, or structure, are considered assistive AI tools and do not require disclosure by authors or reviewers.

- 媒体・日付: Sage の方針の頁。Wayback Machine の保存日 2025-12-26
- URL: https://web.archive.org/web/20251226080551/https://www.sagepub.com/journals/publication-ethics-policies/artificial-intelligence-policy
- 取得日: 2026-11-22
- 検証区分: B
- ライセンス: 表示なし。短い引用に留める
- 備考: 公開元の頁は直接の取得を拒否されたため、Wayback Machine の保存版（保存日 2025-12-26）から取得した。原本の持ち主の頁ではないので B とする。保存版の本文と元の頁の現在の本文が同じとは限らない。2025-12 時点の出版社の自称の方針。学術出版の投稿向けで、一般の文章の規範ではない。上の 2 社と開示の線が違う例

### S046 William Zinsser『On Writing Well』（書誌のみ）

（本文を引用しない。書誌と位置づけだけを頁で確かめた項目）

- 媒体・日付: HarperCollins 豪州の販売頁に「On Writing Well, 30th Anniversary Edition」（電子書籍、ISBN 9780062250506）。著者 William Zinsser。初版の年は、この頁から確かめていない（U）
- URL: https://harpercollins.com.au/products/9780062250506
- 取得日: 2026-11-22
- 検証区分: R
- ライセンス: 要旨のみ
- 備考: 位置づけ（出版社の紹介文の要旨）: イェール大学の講義から生まれた、ノンフィクションの書き方の案内書。簡潔さと明晰さ・書き直し・書き手の声などを扱う、と紹介されている。紹介文の中の書評の引用と数値は取っていない。本の本文は照合していない。書名だけを挙げ、原文の引用はしない

### S047 Barbara Minto『The Pyramid Principle』（書誌のみ）

（本文を引用しない。書誌と位置づけだけを頁で確かめた項目）

- 媒体・日付: 著者の公式サイトに「The Minto Pyramid Principle: Logic in Writing, Thinking and Problem Solving (1996)」と、それが置き換えた「The Pyramid Principle: Logic in Writing and Thinking [1987, reissued in London 2002]」が書かれている。出版元は Minto Books International, Inc.（ロンドン）
- URL: https://barbaraminto.com/textbook
- 取得日: 2026-11-22
- 検証区分: R
- ライセンス: 要旨のみ
- 備考: 位置づけ（著者サイトの紹介文の要旨）: 考えを整理して他者に明快に示す技法。ピラミッド構造で考えを整理する、と紹介されている。コンサルティングで広く使われる、という著者サイト側の自称がある（第三者による確認はしていない）。本の本文は照合していない。ピラミッドの規則の中身は、本から確かめていないので書かない

### S048 木下是雄『理科系の作文技術』（書誌のみ）

（本文を引用しない。書誌と位置づけだけを頁で確かめた項目）

- 媒体・日付: 中公新書 624。著者 木下是雄。中央公論社、1981 年 9 月（国立国会図書館サーチの書誌。244p、NDC 407）
- URL: https://ndlsearch.ndl.go.jp/en/books/R100000002-I000001522014
- 取得日: 2026-11-22
- 検証区分: R
- ライセンス: 要旨のみ（書誌のみ）
- 備考: 公的な書誌のみで、本の本文は照合していない。出版社の頁は取得時に刊行物の一覧へ転送され、この本の頁に着けなかった（U）。「理科系の文章の系譜」の書名として挙げる。内容は書かない

### S049 本多勝一『日本語の作文技術』（書誌のみ）

（本文を引用しない。書誌と位置づけだけを頁で確かめた項目）

- 媒体・日付: 著者 本多勝一。国立国会図書館サーチに、朝日新聞社 1976 年（337p、NDC 816）の記録がある。同サーチには、朝日新聞社・毎日新聞社の別の年の記録もある
- URL: https://ndlsearch.ndl.go.jp/books/R100000002-I000001245522
- 取得日: 2026-11-22
- 検証区分: R
- ライセンス: 要旨のみ（書誌のみ）
- 備考: 公的な書誌のみで、本の本文は照合していない。初出の出版者と年は、書誌から確かめきれていない（U）。朝日新聞出版の頁は取得できなかった。「日本語の修飾の順序・読点」の定番の書名として、書名だけを挙げる。内容は書かない

### S050 共同通信社『記者ハンドブック 新聞用字用語集 第14版』（書誌のみ）

（本文を引用しない。書誌と位置づけだけを頁で確かめた項目）

- 媒体・日付: 共同通信社 編著、共同通信社、2022 年 3 月、751p。国立国会図書館サーチの書誌（NDC 816.07）。書誌は「記者ハンドブック : 新聞用字用語集 第14版」
- URL: https://ndlsearch.ndl.go.jp/books/R100000002-I032007148
- 取得日: 2026-11-22
- 検証区分: R
- ライセンス: 未確認（出版物。引用しない）
- 備考: NDL の書誌の実在だけを確かめた。用語集の本文は紙の本で、Web で読めない。内容は書かない。表記・用字用語の拠り所の例として書誌だけを挙げる。細則は proofreader の持ち分。他の新聞社・放送局の用語集は取得していない（U）

---

## よく引用されるが出典を確認できていないもの（U）

skill では事実・引用として使わない。番号を振らない。取得できなかった理由と状況を書く。

| 項目 | 状況 |
|------|------|
| 「一文は 40 字以内」という数値 | 流通の俗説。出典を確認できていない。載せない。S011 の「50～60字」は別で、出典自身が目安と断る |
| 「人は 20〜28% しか読まない」という数値 | 流通の俗説。出典を確認できていない。載せない |
| 「型どおりの 3 段落」など、型を絶対とする規則 | 出典を確認できていない。S009 の文化庁の解説は、型は固定でないと書く |
| 推敲で「時間を置く」ことの出どころ | 公開の一次は見つからなかった。確かめたのは、声に出す・同僚に見てもらう（S018、S021）だけ |
| Minto のピラミッドの規則の中身、Zinsser・木下・本多の本の本文 | 本を確認していない。書名だけを挙げる（S046〜S049） |
| Zinsser『On Writing Well』の初版の年、本多勝一『日本語の作文技術』の初出の出版者と年 | 取得した頁・書誌から確かめきれていない |
| 起承転結の由来と扱い、日本語の作文指導の歴史 | 取得していない |
| 結論先行が物語・説得・対話に合わない、という批判の一次 | Web で原文を確認できたものがない。S009 は公用文の範囲での留保で、物語への適用は確認できない |
| Pullum「50 Years of Stupid Grammar Advice」（Chronicle Review、2009）と、Language Log のコメントでの推測の一部の撤回の報告 | 取得を拒否（403）された。検索の要約のみ。S037 の論文で代える |
| Redish（2000）・Kern（1980）・Schriver の記述、ISO 24495-1（plain language の国際規格、2023 年） | 原本は未取得。S039 の記事の孫引きの形でしか見ていないので引かない |
| Plain Writing Act of 2010 の民間への適用、英語圏の plain language 運動の歴史 | 頁から確かめていない。S005 は連邦政府の側の文脈 |
| 内閣官房長官通知の文書そのもの | S041 は文化庁の発表の頁。通知の文書は取得していない |
| 国内の官公庁の「分かりやすい文書」の手引（デジタル庁ほか）、新聞社・放送局の用語集の公開範囲 | デジタル庁のデザインシステムで文章の頁を検索したが見つからなかった。共同通信の用語集は書誌のみ（S050）。他社は未取得 |
| 外向けの報告文（公開の事後報告）の型の資料 | 取得していない。実在の事例の本文は引かない |
| 生成 AI の下書きの指針（AP の指針、Science の方針、一般の文章向けの指針） | AP の頁は取得を拒否（403）、Science は検索で出なかった。確かめたのは出版社 3 社（S043〜S045）のみ |
| Google の「Writing for a global audience」「Know your audience」の頁 | 取得していない |
| Diátaxis の採用数（hundreds）、`needs` の頁 | 採用数は作者の自称で外部の確認なし（S030）。`needs` の頁は 404 |
| 文化庁の取得した PDF の版（索引つきの令和 4 年 3 月 8 日の版かどうか）と、頁画像との目視照合 | 確かめていない。抽出した文字列との一致のみ |
| Pullum の閲覧用の版（S036・S037）と出版版の照合、掲載誌と頁 | 出版版は未取得。巻号・頁は未確認 |
