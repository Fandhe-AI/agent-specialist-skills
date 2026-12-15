# designer-ux-research 出典台帳: ユーザビリティ評価の方法

`../sources.md` から分けたファイル。S12〜S19、S21〜S32の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

## 引用の台帳: ユーザビリティ評価の方法（Nielsen・NN/g・Molich）

### S12 Jakob Nielsen（Kate Moran・Feifei Liu が名称・説明・例を更新）

> They are called "heuristics" because they are broad rules of thumb and not specific usability guidelines.
>
> Visibility of System Status
>
> Match Between the System and the Real World
>
> User Control and Freedom
>
> Consistency and Standards
>
> Error Prevention
>
> Recognition Rather than Recall
>
> Flexibility and Efficiency of Use
>
> Aesthetic and Minimalist Design
>
> Help Users Recognize, Diagnose, and Recover from Errors
>
> Help and Documentation

- 媒体・日付: Nielsen Norman Group「10 Usability Heuristics for User Interface Design」, 1994-04-24（最終レビュー 2024-01-30）
- URL: https://www.nngroup.com/articles/ten-usability-heuristics/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 10 項目の項目名は、ページの見出しのとおり、1 から順に Visibility of System Status・Match Between the System and the Real World・User Control and Freedom・Consistency and Standards・Error Prevention・Recognition Rather than Recall・Flexibility and Efficiency of Use・Aesthetic and Minimalist Design・Help Users Recognize, Diagnose, and Recover from Errors・Help and Documentation（日本語の項目名は本 skill の訳）。ページの日付は 1994-04-24 で、文面は後年に更新されている（更新者の名がページに記載。更新の年はページから確認できず、台帳では年を書かない）。定義文・説明文は転載しない（著作権表示あり）。

### S13 Jakob Nielsen

> Users spend most of their time on other sites. This means that users prefer your site to work the same way as all the other sites they already know. Design for patterns for which users are accustomed.

- 媒体・日付: Nielsen Norman Group「Jakob's Law of Internet User Experience」（2 分の動画ページ）, 2017-08-18
- URL: https://www.nngroup.com/videos/jakobs-law-internet-ux/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Jakob の法則の要旨。NN/g の 10 ヒューリスティクスのページにも同趣旨の記述があるが、本台帳には引用していない。外部の一貫性＝他の製品の経験が期待を作る、という論理。

### S14 Rolf Molich

> The nine original heuristics are:
>
> These heuristics were first published in the article “Improving a human-computer dialogue” by Rolf Molich and Jakob Nielsen in Communications of the ACM, March 1990.

- 媒体・日付: DialogDesign「Molich and Nielsen’s heuristics (1990)」（Molich 自身のサイト）
- URL: https://www.dialogdesign.dk/molich-and-nielsens-heuristics-1990/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 最初の 9 項目（1990 年 3 月、CACM）。名称は「単純で自然な対話」「利用者の言葉で話す」「記憶負荷を最小化」「一貫性」「フィードバック」「明示された出口」「ショートカット」「良いエラーメッセージ」「エラー防止」。10 項目版との差は S15 と S12 を比べて確認する。

### S15 Rolf Molich

> Jakob Nielsen’s ten heuristics were published in 1994 in the book “Usability Inspection Methods” by Jakob Nielsen and Robert L. Mack.

- 媒体・日付: DialogDesign「Nielsen’s heuristics (1994)」
- URL: https://www.dialogdesign.dk/nielsens-heuristics-1994/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 10 項目版は 1994 年の書籍（Nielsen & Mack 編）。NN/g のページ日付 1994-04-24 とは「刊行物の年」と「Web ページの日付」で別の事実。年の食い違いではなく出所の違い。

### S16 Jakob Nielsen

> Elaborate usability tests are a waste of resources. The best results come from testing no more than 5 users and running as many small tests as you can afford.
>
> The typical value of L is 31%, averaged across a large number of projects we studied.
>
> The curve clearly shows that you need to test with at least 15 users to discover all the usability problems in the design.
>
> After the first study with five participants has found 85% of the usability problems, you will want to fix these problems in a redesign.
>
> The ultimate user experience is improved much more by 3 studies with 5 users each than by a single monster study with 15 users.
>
> The formula only holds for comparable users who will be using the site in fairly similar ways.
>
> 3 users from each category if testing three or more groups of users
>
> Nielsen, Jakob, and Landauer, Thomas K.: "A mathematical model of the finding of usability problems," Proceedings of ACM INTERCHI'93 Conference (Amsterdam, The Netherlands, 24-29 April 1993), pp. 206-213.
>
> If, for example, you have a site that will be used by both children and parents, then the two groups of users will have sufficiently different behavior that it becomes necessary to test with people from both groups.
>
> L is the proportion of usability problems discovered while testing a single user.

- 媒体・日付: Nielsen Norman Group「Why You Only Need to Test with 5 Users」, 2000-03-18
- URL: https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 「5 人」の原典。主張の中身は「5 人で全部見つかる」ではなく「15 人で全部、だから 5 人の小さな調査を 3 回」という反復の議論。85% は 1 人あたりの発見率 L=31% を置いたモデルの値。利用者層が複数あるときは各層 3 人以上、とページが明記する。誤用の典型は、この条件（同質の利用者・反復）を落として「5 人で十分」だけが流通すること。

### S17 Jakob Nielsen

> If you want a single number, the answer is simple: test 5 users in a qualitative usability study
>
> Quantitative studies (aiming at statistics, not insights): Test at least 20 users to get statistically significant numbers; tight confidence intervals require even more users.
>
> Card sorting: Test at least 15 users per user group.
>
> Eyetracking: Test 39 users if you want stable heatmaps.
>
> Across these many projects, testing more users didn't result in appreciably more insights.
>
> Some clients wanted bigger studies for internal credibility.

- 媒体・日付: Nielsen Norman Group「How Many Test Users in a Usability Study?」, 2012-06-03
- URL: https://www.nngroup.com/articles/how-many-test-users/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 5 人の再論と例外の数値（定量 20 人以上・カードソート 15 人以上・アイトラッキング 39 人）。83 件の自社案件の散布図が根拠（ページ内の図は取得対象外）。「内部の信頼性のために大きく取る」案件があったことも述べる。数値はすべて NN/g の経験則で、統計的な検出力計算ではない。

### S18 Laura L. Faulkner

> It is widely assumed that 5 participants suffice for usability testing.
>
> Some of the randomly selected sets of 5 participants found 99% of the problems; other sets found only 55%.
>
> With 10 users, the lowest percentage of problems revealed by any one set was increased to 80%, and with 20 users, to 95%.

- 媒体・日付: Behavior Research Methods, Instruments, & Computers 35(3), 2003-08, pp. 379-383「Beyond the five-user assumption: benefits of increased sample sizes in usability testing」（PubMed のレコード）
- URL: https://pubmed.ncbi.nlm.nih.gov/14587545/
- 照合に使った取得先: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=14587545&retmode=xml
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 「5 人」への実証的な批判。60 人から無作為に 5 人組を取ると、発見率は 55% から 99% までばらついた。PubMed の抄録（NCBI の公開 API の XML）で照合。本文は未取得なので、課題の種類・対象システム・「問題」の定義などの詳細は確認していない。

### S19 Rolf Molich

> In a CUE-study, a considerable number of professional usability teams independently and simultaneously evaluate the same website, web application, or Windows program.
>
> In other words, if two professional teams independently carry out a usability evaluation of the same product, will they report similar results? The answer turns out to be mostly negative.
>
> It is a widespread myth that five users are enough to find 85 percent of the usability problems in a product.
>
> Five users are enough to drive a useful iterative cycle, but never claim that you found all usability problems—or just half of them—in an interactive system.
>
> In CUE-2, nine teams created 51 different tasks for the same user interface.
>
> Instead, there was virtually no overlap.

- 媒体・日付: DialogDesign「CUE-Studies」（Comparative Usability Evaluation の 10 回の調査の総括）
- URL: https://www.dialogdesign.dk/cue-studies/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 評価の再現性への最も強い批判（引用の直前の見出しは「Five users are not enough.」）。同じ製品を別チームが評価すると結果が一致しない。「5 人は反復を回すには十分だが、問題を網羅したとは言うな」という結論が、Nielsen の議論と矛盾せず誤用だけを正す形になっている。サイトは Molich 個人（DialogDesign）のもの。各 CUE の詳細ページは未取得。CUE の調査年は、このページの引用ブロックからも確認できない（年のある時代に位置づけない）。引用ブロックの範囲では、対象は専門チームによる同じ製品のユーザビリティ評価で、ヒューリスティック評価の結果とは述べていない（ヒューリスティック評価への当てはめは本 skill の推測）。

### S21 Jakob Nielsen

> In a thinking aloud test, you ask test participants to use the system while continuously thinking out loud — that is, simply verbalizing their thoughts as they move through the user interface.
>
> Shut up and let the users do the talking.
>
> Thinking aloud may be the single most valuable usability engineering method.
>
> I wrote this in my 1993 book, Usability Engineering
>
> Biasing user behavior. Prompts and clarifying questions are usually necessary, but from an untrained facilitator, such interruptions can very easily change user behavior.

- 媒体・日付: Nielsen Norman Group「Thinking Aloud: The #1 Usability Tool」, 2012-01-15
- URL: https://www.nngroup.com/articles/thinking-aloud-the-1-usability-tool/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 思考発話法の定義と落とし穴。基本の 3 手順は、代表的な利用者を集める・代表的な課題を与える・黙って利用者に話してもらう（ページの箇条書きを要旨で記す）。「1993 年の著書 Usability Engineering で書いた」と本人が述べる（書名はページ内の記述）。3 つの手順（代表的な利用者・代表的な課題・黙って聞く）と、未訓練の進行役の介入が行動を変えるリスク。

### S22 Kate Moran, Kelley Gordon

> Heuristic evaluations work best when performed by a group of people, not just by one evaluator. This is because each individual (no matter how experienced or expert) is likely to miss some of the potential usability issues.
>
> Ideally, three to five people should independently evaluate the same interface.
>
> However, heuristic evaluations cannot replace user research
>
> Heuristics are guidelines, not laws
>
> your team members should not see each other’s evaluations until their own evaluation is complete

- 媒体・日付: Nielsen Norman Group「How to Conduct a Heuristic Evaluation」, 2023-06-25
- URL: https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ヒューリスティック評価の進め方。独立に 3 から 5 人・結果を見せ合う前に各自が評価・利用者調査の代わりにならない。ページは Nielsen の 1990 年・1994 年・Nielsen & Landauer 1993 を参考文献に挙げる。

### S23 Samhita Tankala, Katie Sherwin

> Card sorting is a research method in which study participants place individually labeled cards into groups according to criteria that make the most sense to them.
>
> When you have over 50 cards, participants may create a large Miscellaneous category and stuff cards in it.
>
> Interpreting card-sorting results can be challenging because users may have different mental models.

- 媒体・日付: Nielsen Norman Group「Card Sorting: Uncover Users' Mental Models for Better Information Architecture」, 2024-02-02
- URL: https://www.nngroup.com/articles/card-sorting-definition/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: カードソートの定義と限界。50 枚超で「その他」が膨らむ。結果の解釈は研究者の力量に依存する。人数は S17（利用者グループごとに 15 人以上）。

### S24 Page Laubheimer

> As we often say at NN/G, if you’re not checking, you’re guessing
>
> Card sorting is a generative method used for discovering possible groupings for your categories or content.
>
> Tree testing, on the other hand, is a method solely used for evaluating a potential navigation hierarchy
>
> Card sorting does not usually produce the exact categorization scheme you should follow.

- 媒体・日付: Nielsen Norman Group「Tree Testing: Evaluate Menu Labels and Categories」, 2023-08-06（最終レビュー 2026-08-19）
- URL: https://www.nngroup.com/articles/tree-testing/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: カードソート（発見）とツリーテスト（検証）の役割分担。ツリーテストは見た目・文言の実装前に、階層とラベルだけで見つけられるかを測る。「その他」カテゴリは参加者が作っても、実サイトでは避けられる、という警告つき。

### S25 Christian Rohrer

> This distinction can be summed up by contrasting "what people say" versus "what people do" (very often the two are quite different).
>
> The purpose of attitudinal research is usually to understand or measure people's stated beliefs, but it is limited by what people are aware of and willing to report.
>
> Unfortunately, many design teams only use one or two methods that they are most familiar with.

- 媒体・日付: Nielsen Norman Group「When to Use Which User-Experience Research Methods」, 2022-07-17（最終レビュー 2026-07-15。ページ表示の日付）
- URL: https://www.nngroup.com/articles/which-ux-research-methods/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 態度（言うこと）と行動（すること）・質的と量的・利用状況の 3 軸で 20 の手法を整理。「手法を 1、2 個に偏らせない」という警告。カードソートは態度寄り、ユーザビリティテストは行動寄りという位置づけが選定の根拠になる。

### S26 Raluca Budiu

> Qualitative data offer a direct assessment of the usability of a system: researchers will observe participants struggle with specific UI elements and infer which aspects of the design are problematic and which work well.
>
> Quantitative data offer an indirect assessment of the usability of a design.
>
> Knowing that only 40% of the participants are able to complete a task doesn’t say why users had trouble with that task or how to make it easier.

- 媒体・日付: Nielsen Norman Group「Quantitative vs. Qualitative Usability Testing」, 2017-10-01
- URL: https://www.nngroup.com/articles/quant-vs-qual/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 質的は直接の評価、量的は間接の評価。量的データは「なぜ」と「どう直すか」を言わない。比較の基準（競合・前版）が無い数値は解釈しにくい。

### S27 Page Laubheimer

> The System Usability Scale is a post-test questionnaire containing 10 different questions that address the usability and learnability of a system.
>
> Do not alter the order or the wording of the SUS questions if you want to compare your score with the scores collected from other designs.
>
> However, the 0–100 score is not equivalent to a percentage score, such as on an exam — Jeff Sauro has done extensive benchmarking of SUS scores on many different systems, and has found an average SUS score of 68 across 500 studies.
>
> Collecting quantitative data with small sample sizes (such as the 5 users we typically recommend during formative, qualitative usability testing) will almost certainly not generate statistically significant findings.
>
> they are rarely meaningful by themselves, with no performance data (such as success rates or task times) to complement them.
>
> For your site’s usability to be in the top 10% of all sites, you would need a score of 80 or higher, whereas a score of 73 would place you only in the top 30%.
>
> It was invented by John Brooke at Digital Equipment Corporation.

- 媒体・日付: Nielsen Norman Group「Beyond the NPS: Measure Perceived Usability with the SUS, NASA-TLX, and the Single Ease Question」, 2018-02-11（最終レビュー 2026-08-19）
- URL: https://www.nngroup.com/articles/measuring-perceived-usability/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: SUS の使い方の注意。平均 68（Sauro、500 件の調査）・80 以上で上位 10%、73 では上位 30% にとどまる、という NN/g の記述はページ内の数値で、Sauro 側の原典（MeasuringU）は未取得。小標本の平均点を大きく語らない。質問の順序・文言を変えない。成績（成功率・時間）と併用する。

### S28 Jakob Nielsen

> People rarely read Web pages word by word; instead, they scan the page, picking out individual words and sentences.
>
> In research on how people read websites we found that 79 percent of our test users always scanned any new page they came across; only 16 percent read word-by-word.

- 媒体・日付: Nielsen Norman Group「How Users Read on the Web」, 1997-09-30
- URL: https://www.nngroup.com/articles/how-users-read-on-the-web/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1997 年の調査（Web の黎明期）。79%・16% は当時の被験者の値で、現在の利用者に当てはめる根拠にはならない。「流し読みが基本」という方向性の根拠に留める。

### S29 Maria Rosala, Kara Pernice

> A user interview is a research method where the interviewer asks participants questions about a topic, listens to their responses, and follows up with further questions to learn more.
>
> If we want to know what users actually do, we need to observe them or collect data about their behavior
>
> If the interviewer asks many leading questions, the validity of the data will be compromised.
>
> Treat user interviews like a research study, not an informal chat.
>
> Poor or faulty recollection
>
> Social-desirability bias

- 媒体・日付: Nielsen Norman Group「User Interviews 101」, 2023-09-17（最終レビュー 2026-07-15）
- URL: https://www.nngroup.com/articles/user-interviews/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: インタビューは態度の手法で、行動の観察の代わりにならない。想起の誤り・細部の欠落・社会的望ましさの偏りが限界。誘導質問で妥当性が崩れる。

### S30 Marieke McCloskey

> The most effective way of understanding what works and what doesn’t in an interface is to watch people use it
>
> Poorly written tasks often focus too much on forcing users to interact with a specific feature, rather than seeing if and how the user chooses to use the interface.

- 媒体・日付: Nielsen Norman Group「Turn User Goals into Task Scenarios for Usability Testing」, 2014-01-12
- URL: https://www.nngroup.com/articles/task-scenarios-usability-testing/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 課題文の設計。機能を触らせる課題ではなく、利用者の目的を場面つきで与える。課題文が答えの経路を言ってはならない（GOV.UK の同趣旨は S38）。

### S31 Taylor Dykes

> A persona is a fictional, yet realistic, description of a typical or target user of the product.
>
> Personas must be based on user research to accurately represent a product’s users.
>
> Personas might be made-up people, but they should be based on information about real people.

- 媒体・日付: Nielsen Norman Group「Personas Make Users Memorable」, 2025-10-03
- URL: https://www.nngroup.com/articles/persona/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ペルソナの定義と前提（調査に基づくこと）。推進側の文書。形骸化への批判は S64 と S65。

### S32 Megan Chan（Jakob Nielsen の 2010 年の記事の更新版とページが記す）

> A mental model is what the user believes about the system (web, application, or other kind of product) at hand.
>
> A prime goal for designers is to ensure that the user interface clearly communicates the nature of the system so that users form accurate (and thus useful) mental models.

- 媒体・日付: Nielsen Norman Group「Mental Models」, 2024-01-26（最終レビュー 2026-09-01）
- URL: https://www.nngroup.com/articles/mental-models/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: メンタルモデル（NN/g の用法）は「利用者がそのシステムについて信じていること」。Indi Young の手法（人の目的の達成に至る認知の構造）とは別物として扱う（S53 は別の用法の例）。
