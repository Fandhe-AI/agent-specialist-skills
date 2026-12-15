# designer-ux-writing 出典台帳: 確かめ方と研究

`sources.md` から主題別に分けた出典台帳の一部（S154〜S174 の 21 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 確かめ方と研究

### S154 科研費 研究課題 19300277（柴崎秀子ほか）「リーダビリティー」の成果概要

> 学年=-0.148*文章中の平仮名の割合+1.585*1文の平均述語数-0.117*1文の平均文字数-0.126*1文の平均文節数+15.581

- 媒体・日付: KAKEN（科学研究費助成事業データベース）、基盤研究（B）、研究期間 2007〜2008 年度、研究代表者 柴崎秀子（長岡技術科学大学）
- URL: https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-19300277/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 国語の教科書をデータベースにして作った、平仮名の割合・述語数・文の文字数・文節数から学年（小学 1 年〜中学 3 年）を推定する式。数値: 出典あり（係数）。対象は教科書の文章で、UI の短い文言に当てはめる根拠ではない。式の学年は日本語母語話者の児童生徒の基準

### S155 textlint-rule-preset-smarthr（SmartHR の文章校正ルール集）README

> "sentence-length": { "max": 120 },

- 媒体・日付: GitHub kufu/textlint-rule-preset-smarthr、package.json の version 1.38.3（commit d453c24）、MIT License（package.json の license 欄）
- URL: https://github.com/kufu/textlint-rule-preset-smarthr
- URL（原稿）: https://raw.githubusercontent.com/kufu/textlint-rule-preset-smarthr/d453c24625d2f5a5e0f2ffaffc7de83c988d2c44/README.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 一文の最大文字数の既定値が 120。二重否定（no-double-negative-ja）・冗長表現（ja-no-redundant-expression）の検出も既定で有効。数値は「ツールの既定値」で、読みやすさの研究値ではない。リポジトリに LICENSE ファイルは無く（404）、MIT は package.json の記載による

### S156 Pete Gale（GDS ユーザーリサーチ）

> I then asked them to underline things that made them feel more confident about the service in green, and things that made them feel less confident in red.

- 媒体・日付: GOV.UK User research blog "A simple technique for evaluating content", 2014-09-02
- URL: https://userresearch.blog.gov.uk/2014/09/02/a-simple-technique-for-evaluating-content/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 後に「ハイライター法」と呼ばれる方法の記録。調査の最後に印刷した文面へ緑と赤で線を引いてもらい、参加者分を重ねて濃淡を見る。測るのは「安心できるか」で、理解度そのものではない。OGL v3.0

### S157 John Waterworth（GDS ユーザーリサーチ）

> If I had to guess, I'd say that for government services, 60% of our user research and design effort is about the words we use
> Ask people to explain your words
> Ask people to think aloud

- 媒体・日付: GOV.UK User research blog "What does this mean? Tips for testing your words", 2015-07-01
- URL: https://userresearch.blog.gov.uk/2015/07/01/what-does-this-mean-tips-for-testing-your-words/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 言葉の確かめ方の一覧（利用者が使う語を聞く、言葉を説明してもらう、思考発話、次に何が出ると思うかを聞く など）。60% は本人が推測と断った値で、数値の根拠に使わない。OGL v3.0

### S158 18F（米国 GSA）Methods

> Users highlight text that they think is clear in one color. Then they highlight text they think is confusing in a different color.

- 媒体・日付: 18F Methods "Content highlighter testing"（ページに Archived as of January 20, 2025 の表示）
- URL: https://guides.18f.org/methods/validate/content-highlighter-testing/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ハイライター法を「分かる／分からない」の 2 色で行う版。S156 の「安心できるか」と測る対象が違う。18F は 2025 年に保存版扱いになっている（時点情報）。米国政府の著作物

### S159 Jakob Nielsen（NN/g）

> They don't. People rarely read Web pages word by word; instead, they scan the page, picking out individual words and sentences.
> In research on how people read websites we found that 79 percent of our test users always scanned any new page they came across; only 16 percent read word-by-word.

- 媒体・日付: NN/g "How Users Read on the Web", 1997-09-30
- URL: https://www.nngroup.com/articles/how-users-read-on-the-web/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 流し読みを前提にした書き方（強調語、意味のある小見出し、箇条書き、1 段落 1 論点、結論から書く、語数を半分以下に）の出発点。数値: 出典あり（NN/g 自身の調査の報告）。ただし参加者数・課題はこの記事に無い。1997 年のデスクトップの Web が対象。著作権表示のみ

### S160 John Morkes・Jakob Nielsen（NN/g）

> A study of five different writing styles found that a sample Web site scored 58% higher in measured usability when it was written concisely, 47% higher when the text was scannable, and 27% higher when it was written in an objective style instead of the promotional style used in the control condition and many current Web pages. Combining these three changes into a single site that was concise, scannable, and objective at the same time resulted in 124% higher measured usability.

- 媒体・日付: NN/g "Concise, SCANNABLE, and Objective: How to Write for the Web"（記事の表示日 1997-01-01）
- URL: https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値: 出典あり（研究者本人の報告）。「usability」は作業時間・誤り・記憶・構造の把握などを合成した指標で、1 つの観光案内サイト（Nebraska の例文）での比較。宣伝調をやめるだけで成績が上がった点を、誇張を割り引くための認知負荷と推測している（S159 の記事に推測と明記）。今の UI 文言へそのまま当てはめない

### S161 Jakob Nielsen（NN/g）

> On the average Web page, users have time to read at most 28% of the words during an average visit; 20% is more likely.
> In the study, the authors instrumented 25 users' browsers and recorded extended information about everything they did as they went about their normal Web activities.
> After cleaning the dataset, I was left with 45,237 page views for my analysis.

- 媒体・日付: NN/g "How Little Do Users Read?", 2008-05-05
- URL: https://www.nngroup.com/articles/how-little-do-users-read/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値: 出典あり（NN/g 自身の再分析の一次報告）。ただし元データの論文は未取得で、Weinreich, Obendorf, Herder, Mayer "Not Quite the Average: An Empirical Study of Web Use"（ACM Transactions on the Web, vol. 2, no. 1, 2008-02）の 59,573 ページビューのデータを Nielsen が提供を受けて再分析した値（記事の記述）。上限の推定であり、実測の読了率ではない

### S162 Kara Pernice（NN/g）

> Eyetracking research shows that people scan webpages and phone screens in various patterns, one of them being the shape of the letter F.

- 媒体・日付: NN/g "F-Shaped Pattern of Reading on the Web: Misunderstood, But Still Relevant (Even on Mobile)", 2017-11-12
- URL: https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: F 字は 2006 年に NN/g が見つけた型の 1 つで、唯一の型ではないと見出しで明言する（"The F-Shaped Pattern Is Not the Only Scanning Pattern"）。F 字は利用者にも事業者にも悪い結果で、見出しや強調で避けるべきものと書く。「F 字に配置せよ」という誤用の訂正に使える（本 skill の整理）

### S163 Jakob Nielsen（NN/g）

> If users get 60% or more right on average, you can assume the text is reasonably comprehensible for the specified user profile employed to recruit test participants

- 媒体・日付: NN/g "Cloze Test for Reading Comprehension", 2011-02-28
- URL: https://www.nngroup.com/articles/cloze-test-reading-comprehension/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: クローズテスト（一定間隔で語を抜き、補ってもらう）は読みやすさの公式ではなく理解度を測る、と書く。60% の基準の元の研究（クローズ法の Taylor 1953 や、その後の基準研究）は数値: 原論文未取得。NN/g の目安として使う

### S164 Tim Neusesser（NN/g）

> A/B testing is great at providing insights into how user behavior changes but will not provide any insights into why these changes occur.

- 媒体・日付: NN/g "A/B Testing 101", 2024-08-30
- URL: https://www.nngroup.com/articles/ab-testing/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: A/B テストの限界（流入の少ないページに向かない、理由が分からない、ガードレール指標を見る）を挙げる。文言の A/B テストで「勝った」案の理由を、質的な確かめ方で補う根拠

### S165 Ron Kohavi ほか（Microsoft）

> only one third of ideas tested at Microsoft improved the metric(s) they were designed to improve.

- 媒体・日付: Kohavi, Deng, Frasca, Longbotham, Walker, Xu "Trustworthy Online Controlled Experiments: Five Puzzling Outcomes Explained", KDD 2012（PDF）
- URL: https://exp-platform.com/Documents/puzzlingOutcomesInControlledExperiments.pdf
- 取得日: 2026-11-16
- 検証区分: A（PDF を `pdftotext` で文字にして照合）
- 備考: 数値: 出典あり。同じ著者らの先行論文 "Online Experimentation at Microsoft" の値を引いたもので、先行論文の該当箇所は S174 で照合した。本論文は、実験の結果が直観に反する・誤って見える 5 例を説明する。文言の改善案の多くは効かない、効いたように見える結果も疑う、という根拠

### S166 Douglas Bowman（stopdesign。本文で Google 初のビジュアルデザイナーだったと書く）

> Yes, it’s true that a team at Google couldn’t decide between two blues, so they’re testing 41 shades between each blue to see which one performs better. I had a recent debate over whether a border should be 3, 4 or 5 pixels wide, and was asked to prove my case.

- 媒体・日付: stopdesign "Goodbye, Google", 2009-03-20
- URL: https://stopdesign.com/journal/2009/03/20/goodbye-google.html （旧 URL /archive/2009/03/20/goodbye-google.html から転送される）
- 取得日: 2026-11-16
- 検証区分: C（退職時の個人の論評）
- 備考: すべての判断をデータで証明させる文化への批判。結果や売上効果は書いていない（「41 shades」の売上の話は本文に無い）。「文言を A/B テストだけで決める」ことの限界を論じる材料。著作権表示（All rights reserved）

### S167 Jared M. Spool

> Yet, it turns out this form was preventing customers from purchasing products from a major e-commerce site, to the tune of $300,000,000 a year.
> They took away the Register button. In its place, they put a Continue button with a simple message

- 媒体・日付: Center Centre "The $300 Million Button"（記事の表示日 2009-01-14）
- URL: https://articles.centercentre.com/three_hund_million_button/
- 取得日: 2026-11-16
- 検証区分: A（引用の逐語）
- 備考: 数値: 検証不能（対象サイトは匿名）。購入前にログインか登録を求めるフォームのボタンを「Continue」に変え、会員登録を不要にした、という本人の報告（要旨）。もとは Luke Wroblewski の書籍のために書いたと記事が書く。ボタンの文言だけでなく、手順の設計の変更である点に注意。著作権表示

### S168 Janice C. Redish・Jack Selzer（論文の要旨）

> Readability formulas are inadequate measures of how difficult written material is for adult readers, say these authors.

- 媒体・日付: Penn State の研究業績ページ "The Place of Readability Formulas in Technical Communication"（1985）
- URL: https://pure.psu.edu/en/publications/place-of-readability-formulas-in-technical-communication/
- 取得日: 2026-11-16
- 検証区分: R（"say these authors" とあるとおり第三者の要約文）。逐語は照合済み
- 備考: 論文本文は取得していない。読みやすさの公式を成人の文書の難しさの尺度に使うことへの批判の古い根拠

### S169 Caroline Jarrett（Ginny Redish との共著）

> But a number isn’t useful if it isn’t reliable, valid, or meaningful.

- 媒体・日付: Effortmark "Readability Formulas: seven reasons to avoid them and what to do instead", 2019-07-29（2025-11-20 更新の表示）
- URL: https://www.effortmark.co.uk/readability-formulas-seven-reasons-to-avoid-them-and-what-to-do-instead/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公式を避ける 7 つの理由（信頼性が無い、妥当でない、語の意味を見ない、成人に学年は無意味、段落の文章を前提にする、点数のための書き直しは要点を外す、ほか）を挙げ、利用者に試してもらう方法を勧める。Flesch Reading Ease・Flesch-Kincaid・SMOG・Gunning Fog・Dale-Chall が何を数えるかの説明も持つ。ページに Creative Commons Attribution 4 の表示があるが、記事本文への適用か写真への適用かは確認していない

### S170 Center for Plain Language（Schriver の研究の紹介）

> Schriver finds that readability formulas are often unreliable and invalid methods of evaluating text quality.

- 媒体・日付: Center for Plain Language "Research review finds most readability formulas outdated and overrated"（ページ内の日付 2018-02-07）
- URL: https://centerforplainlanguage.org/most-readability-formulas-outdated/
- 取得日: 2026-11-16
- 検証区分: R（団体による研究の紹介文）。逐語は照合済み
- 備考: 紹介されている研究は Karen Schriver "Plain Language in the United States Gains Momentum: 1940–2015"。原論文は取得していない。平易さの評価は利用者での検証を基準にすべきという主張の紹介

### S171 jReadability（日本語文章難易度判定システム）

> 日本語文章のテキストを入力すると、その難易度を6段階で判定します。

- 媒体・日付: jReadability Portal（Copyright © 2017 - Jaeho Lee, Yuriko Sunakawa, Keiko Hori, Yoichiro Hasebe）
- URL: https://jreadability.net/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 日本語の学習者と教師のための Web システムと自ら書く。日本語 UI の文言の評価に使えるかは確かめられていない（S172 の限界を参照）

### S172 LEE Jaeho（研究代表者。筑波大学）ほか（KAKEN 25370573 の研究成果報告）

> utilizing leveled corpora mainly consisting of text from textbooks of Japanese, we produced the following formula to measure the readability level of a given text in six scales

- 媒体・日付: KAKEN "Development of a text readability assessment system to support reading activities in Japanese language education"（英語版ページ。報告は 2013〜2015 年度。日本語の課題名は取得していない）
- URL: https://kaken.nii.ac.jp/en/grant/KAKENHI-PROJECT-25370573
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 式は、平均文長・漢語率・和語率・動詞の比率・助動詞の比率の重み付き和（R2=.896 と報告。数値: 出典あり、研究者の報告）。日本語教科書を主とする学習者向けのコーパスで作られており、母語話者向けの短い UI 文言（ボタン・エラー）を測る前提ではない（本 skill の整理）

### S173 Sarah Richards（GDS。インタビューの書き起こし）

> Our research shows us that people only read about 20-28% of a page

- 媒体・日付: GDS blog "What we mean when we talk about content design", 2014-03-14（S187 と同じ書き起こし）
- URL: https://gds.blog.gov.uk/2014/03/14/what-we-mean-when-we-talk-about-content-design/
- 取得日: 2026-11-16
- 検証区分: R（数値の元の調査が示されていない発言。逐語は照合済み）
- 備考: 数値: 原論文未取得。「our research」とされるが調査の報告は示されず、値は NN/g（S161）の推定と一致する。数値の根拠には S161 を使い、この発言は GDS が流し読みを前提にした記録としてだけ使う

### S174 Ron Kohavi・Thomas Crook・Roger Longbotham（Microsoft）

> only about one-third were successful at improving the key metric!

- 媒体・日付: "Online Experimentation at Microsoft"（PDF。Third Workshop on Data Mining Case Studies and Practice Prize で 3 位と冒頭に記載。年は PDF の取得範囲で確かめていない）
- URL: https://exp-platform.com/Documents/ExP_DMCaseStudies.pdf
- 取得日: 2026-11-16
- 検証区分: A（PDF を `pdftotext` で照合。2 段組のため直前の文は別の段と混ざる。引用は混ざらない範囲に限った）
- 備考: 数値: 出典あり（当事者の一次報告）。主要な指標の改善を狙って設計・実施した実験のうち、改善できたのは約 3 分の 1 だった、という報告。対象は Microsoft の実験で、文言の変更に限らない
