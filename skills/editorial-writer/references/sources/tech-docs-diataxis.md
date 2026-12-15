# editorial-writer 出典台帳: 技術文書の指針と文書の種類

`../sources.md` から分けたファイル。S018〜S022、S024〜S032の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

### S018 Google「Voice and tone」

> Try reading parts of your document out loud, or at least mouthing the words.

> If you're uncertain about your phrasing or tone, ask a colleague to take a look.

> Don't try to write exactly the way you speak; you probably speak more colloquially and verbosely than you should write, at least for developer documentation.

- 媒体・日付: Google for Developers の developer documentation style guide。「Voice and tone」。頁表示は Last updated 2026-05-27 UTC
- URL: https://developers.google.com/style/tone
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁の本文は CC BY 4.0（出典の表示が条件。コードは Apache 2.0）。短く引用する
- 備考: 頁は「話したままは書かない」と書く。Microsoft の「Write like you speak」と読み合わせる場合は出典と範囲を添える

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
- 備考: 手順の書き方（番号つきの段階・導入の一文）までを扱う。手順書そのものの作成は writer の持ち分の外縁

### S021 Microsoft Writing Style Guide「Top 10 tips for Microsoft style and voice」

> Lead with what's most important.

> Read your text aloud.

> Shorter is always better.

- 媒体・日付: Microsoft Learn。メタデータの ms.date は 2026-07-02
- URL: https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: CC BY 4.0（リポジトリ MicrosoftDocs/microsoft-style-guide の LICENSE で確認。頁の脚注の表示は未確認。コードは MIT）
- 備考: 自社の製品・サービスの文章の型で、画面の文言とマーケティングの文の例が多い。「Shorter is always better.」は出典自身の強い主張である。使うときは出典と範囲を添える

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

> The first rule of teaching is simply: don’t try to teach.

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

> Explanatory guides provide context and background.

> Explanation joins things together, and helps answer the question why?

> It can contain opinions and take perspectives.

- 媒体・日付: Diátaxis の start-here。日付の表示なし
- URL: https://diataxis.fr/start-here/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める

### S029 Diátaxis（種類を混ぜることの問題）

> Crossing or blurring the boundaries described in the map is at the heart of a vast number of problems in documentation.

> It’s a distinction that’s often not made; in fact the single most common conflation made in software product documentation is that between the tutorial and the how-to guide.

> Often, writers of tutorials who are anxious that their students should know things overload their tutorials with distracting and unhelpful explanation.

- 媒体・日付: Diátaxis の start-here（1・3 つ目）と tutorials-how-to の頁（2 つ目）。日付の表示なし
- URL: https://diataxis.fr/start-here/ 、https://diataxis.fr/tutorials-how-to/
- 取得日: 2026-11-22
- 検証区分: A
- ライセンス: 頁表示は Copyright © Daniele Procida。利用許諾の明示は未確認。短い引用に留める
- 備考: 混ぜると問題が起きる、という作者の主張。効果を測った研究の引用ではない

### S030 Diátaxis（作者の位置づけ。自称）

> You don’t have to believe in it and there is no exam. It is a wholly pragmatic approach.

> Its principles have been adopted successfully in hundreds of documentation projects.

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
- 備考: 作者本人の頁なので A。内容は枠組みの限界についての本人の記述で、functional quality には対処できないが、それに資することはできる、という留保

### S032 Hillel Wayne「My Problem With the Four-Document Model」（Diátaxis への批判）

> My problem is that it’s not a universal or comprehensive model: there’s a lot of documentation people need to write that doesn’t neatly fit the model.

> People use the model even when it’s not the right choice and they don’t vary up the format even when they should.

- 媒体・日付: 個人のブログ記事。頁に「Posted on Jul 05, 2023」。Diátaxis（記事では 4doc）が道具の文書向けで、言語・フレームワークには合わないという主張
- URL: https://hillelwayne.com/post/problems-with-the-4doc-model/
- 取得日: 2026-11-22
- 検証区分: C
- ライセンス: 頁に「© 2026 Hillel Wayne」の表示。短い引用に留める
- 備考: 批判側の主張。本人の原文で逐語を確認したのみで、主張の正しさは確認していない。筆者の経歴は頁から確認していない
