# editorial-proofreader 出典台帳: 機械の検査の範囲と限界

`../sources.md` から分けたファイル。S028〜S034の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

### S028 textlint（自然言語のための pluggable な linting ツール）の説明

- 要旨のみ: 逐語の引用は置かない（MIT ライセンスの許諾文を同梱する方向は取らず、要旨で使う）
- 要旨（本 skill 側の言葉。発言者・著者の発言ではない）: textlint は、JavaScript 製の、自然言語の文章の検査の道具で、自然言語の文章の検査は難しいが、プラグインの方式でこの問題に取り組む、と作者の公式サイトは述べる。README の「Features」は、規則が同梱されていないと書く。検査できる範囲は、利用者が入れた規則が決める。個々の規則の質は、この記述から言えない。README は、一部の規則が自動修正でき、変更せず結果だけ見る実行もあると書く（引かない）。設定やルールの一覧は写していない。
- 媒体・日付: textlint の公式サイト（https://textlint.org/）の冒頭の説明と、GitHub のリポジトリの README。日付は頁に表示がない。取得時の README は master の版
- URL: https://textlint.org/ 、https://raw.githubusercontent.com/textlint/textlint/master/README.md
- 取得日: 2026-11-22
- 検証区分: B（要旨のみ。要旨は保存した頁・README と読み合わせたが、引用を置かないので逐語の照合は行っていない。道具の能力の評価は、この記述から言えない）
- ライセンス: MIT（リポジトリの LICENSE。Copyright (c) 2014-present azu。https://github.com/textlint/textlint/blob/master/LICENSE ）。帰属は「textlint（azu）」と LICENSE の URL。サイトの文章の許諾は未確認。逐語は置かない
- 備考: 範囲: 日本語を含む自然言語の文章を対象にした、JavaScript 製の文章の検査の道具の作者の自称。

### S029 textlint-rule-preset-ja-technical-writing の README

- 要旨のみ: 逐語の引用は置かない（MIT ライセンスの許諾文を同梱する方向は取らず、要旨で使う）
- 要旨（本 skill 側の言葉。発言者・著者の発言ではない）: 日本語の技術文書向けの規則の集まりの README は、既定の設定が全体的に少し厳しめなので、文章に合わせて設定値を変更する必要がある、と書く。規則によっては例外を指定でき、例外を明示しつつ利用することを想定する、と書く。ルールの一覧・設定の値は写していない。既定値を規範として書かない。
- 媒体・日付: textlint-ja（GitHub の組織）のリポジトリ。取得は master の README。日付は未確認
- URL: https://github.com/textlint-ja/textlint-rule-preset-ja-technical-writing
- 取得日: 2026-11-22
- 検証区分: B（要旨のみ。要旨は保存した README と読み合わせたが、引用を置かないので逐語の照合は行っていない）
- ライセンス: MIT（LICENSE: Copyright (c) 2016 azu。https://github.com/textlint-ja/textlint-rule-preset-ja-technical-writing/blob/master/LICENSE ）。帰属は「textlint-ja（azu）」と LICENSE の URL。逐語は置かない
- 備考: 範囲: 日本語の技術文書向けの textlint のルールの集まりで、道具の作者の自称。

### S030 prh（proofreading-helper）の README

- 要旨のみ: 逐語の引用は置かない（MIT ライセンスの許諾文を同梱する方向は取らず、要旨で使う）
- 要旨（本 skill 側の言葉。発言者・著者の発言ではない）: prh の README は、校正を手伝うライブラリと自称する。また、これからは編集者が校正情報を作り、著者が執筆しながら自分で校正を行うようになる、と作者の見立てを書く。一般の事実ではない。表記ゆれなどの校正の情報を辞書の形で作り、書き手が書きながら検査する道具である。辞書の書き方・ルールの例は写していない。
- 媒体・日付: prh（vvakame のリポジトリ）。日付は未確認
- URL: https://github.com/prh/prh
- 取得日: 2026-11-22
- 検証区分: B（要旨のみ。要旨は保存した README と読み合わせたが、引用を置かないので逐語の照合は行っていない。作者の自称）
- ライセンス: MIT（LICENSE: Copyright (c) 2026 vvakame。https://github.com/prh/prh/blob/master/LICENSE ）。帰属は「prh（vvakame）」と LICENSE の URL。逐語は置かない
- 備考: 範囲: 表記ゆれなどの校正の道具の作者の自称で、検査の質の評価ではない。

### S031 Qiao Wang・Zheng Yuan「Assessing the Efficacy of Grammar Error Correction: A Human Evaluation Approach in the Japanese Context」（2024）

> indicating the model’s high accuracy but also its conservativeness.

> context-dependent errors, notably those related to tense and noun number, as well as those possibly influenced by the students’ first language (L1), remained particularly challenging.

- 媒体・日付: 研究論文（arXiv:2402.18101v2、2024-02-29）。ACL Anthology の頁は LREC-COLING 2024（2024 年 5 月、1666〜1672 頁）の論文として同じ題を載せる（arXiv 版と掲載版の本文の同一性は未照合）。1 つ目は要旨の文の後半（誤り検出の適合率・再現率の数値を述べた文に続く）、2 つ目は要旨の文の一部
- URL: https://arxiv.org/pdf/2402.18101v2（掲載版の頁: https://aclanthology.org/2024.lrec-main.146/ ）
- 取得日: 2026-11-22
- 検証区分: A（論文の要旨。評価の結果は論文の主張で、再現は確認していない。引用は断片を含む。この文献の引用は 2 文）
- ライセンス: arXiv 版に表示なし。ACL Anthology の頁は一般的な条件を書くが、この論文の個別の表示は確認していない。短い引用に留める（2 文）
- 備考: 範囲: 日本の大学生の英語の作文と、系列タグ付けの訂正モデル。英語の学習者の文章の検査で、日本語の校正の検査（表記ゆれ・誤字の検出）には直接当てはまらない。要旨（本 skill 側）: 機械の訂正は慎重で見落としが多く、文脈に依存する誤りが難しい。要旨は全データでの訂正の適合率・再現率の数値も書く（引用の外。出典の側の値）

### S032 James Venema「Automated Editing of EFL Student Writing: A Comparison of Microsoft Word and Google Docs」（2023）

> However, the rarity of this kind of editing suggestion indicates that automated grammar checkers will not be replacing writing teachers any time soon.

> However, correcting one error while leaving another unresolved in the very same clause could result in a false level of confidence regarding a sample of writing that is still objectively incorrect or problematic.

- 媒体・日付: 研究論文（愛知教育大学研究報告 教育科学編 第 72 輯、pp. 81–87、2023-03）。EFL の学生の約 12,000 語の作文を、Word と Google Docs の内蔵の文法検査で比べた。1 つ目は結論に近い節（複雑な訂正の例の後）、2 つ目は検査が一部の誤りだけ直した例の後の考察
- URL: https://aue.repo.nii.ac.jp/record/8580/files/kenkyo728187.pdf
- 取得日: 2026-11-22
- 検証区分: A（論文自体の本文。研究の範囲は 1 つの学生の作文の標本で、論文自身も標本の小ささに触れる。この文献の引用は 2 文）
- ライセンス: 表示なし（リポジトリの頁にもライセンスの表示は確認できなかった）。短い引用に留める（2 文）
- 備考: 範囲: 日本の大学の、英語を外国語として学ぶ学生の英語の作文と、Word・Google Docs の文法検査。日本語の校正の検査には直接当てはまらない。要旨（本 skill 側）: 検査が一部の誤りだけ直して他を残すと、なお誤りの残る文章に誤った安心を与えうる。論文は先行研究の引用を含む（孫引きになるので引かない）。論文の主な結論（Google Docs が Word より多くの誤りを見つけた）は、本 skill の論点の外なので引かない

### S033 Anne Curzan『Fixing English』第 3 章「Checking grammar and grammar checkers」（2014）の要旨

> The assumed authority of the Microsoft grammar checker, combined with its ubiquity, make it arguably the most powerful prescriptive language force in the world at this point.

> The embedding of the grammar checker into the Microsoft Word program, with no author’s name attached, can make its rules and advice seem neutral and authoritative; its similarities to published usage guides can become almost hidden.

- 媒体・日付: 書籍（Cambridge University Press、2014、pp. 64–92）の章の Summary（出版社の頁の掲載）。著者 Anne Curzan（Michigan 大学）。章の本文は有料で未取得
- URL: https://www.cambridge.org/core/books/abs/fixing-english/checking-grammar-and-grammar-checkers/E7D4A4DC6A105A12244D45AA0790FDEC
- 取得日: 2026-11-22
- 検証区分: A（出版社の頁の章の要旨のみ。本文は引いていない。この文献の引用は 2 文）
- ライセンス: 表示なし（出版社の頁）。短い引用に留める（2 文）
- 備考: 範囲: 英語の文法検査（Microsoft Word の内蔵）と、米国の英語の規範の議論。要旨（本 skill 側）: 文法検査の規則と助言が、著者名のない中立で権威のあるものに見え、公刊の用法の手引との類似が隠れうる。要旨の挙げる例は英語の関係代名詞の規則で、日本語の校正の検査には直接当てはまらない。「世界でもっとも強い」は要旨の語で、比較の根拠は章の本文にあり未確認

### S034 Abdallah Abu Qub'a・Mohammed Nour Abu Guba・Shehdeh Fareh「Exploring the use of grammarly in assessing English academic writing」（Heliyon、2024）

- 要旨のみ: 逐語の引用は置かない（CC BY-NC 4.0 で、非営利条項があるため）
- 要旨（本 skill 側の言葉。発言者・著者の発言ではない）: 英語の学術的な文章に対する Grammarly の指摘を、指摘が実際に誤りかどうかで分類した研究。指摘を出しすぎて、実際には誤りでない指摘（偽陽性）が多く、用法が任意の場合も考慮しない。結論は、曖昧な用法を見直す手がかりにはなるが、学術的な英文の評価の信頼できる道具とは見えない、というもの（要旨の趣旨）。
- 媒体・日付: 研究論文（Heliyon 10(15):e34893、2024-07-22、Elsevier）。PMC の掲載
- URL: https://pmc.ncbi.nlm.nih.gov/articles/PMC11327564/
- 取得日: 2026-11-22
- 検証区分: B（要旨のみ。本文は取得したが、逐語を載せられないので要旨の言い換えに留める。頁の要旨の記述と本要旨が合うことを読み合わせた（逐語の照合は行わない））
- ライセンス: CC BY-NC 4.0（頁の表示「open access article under the CC BY-NC license」）。非営利条項があるので、逐語は置かない
- 備考: 範囲: 英語の学術的な文章と、1 つの商用の検査ツール（Grammarly）。国内の校正ツール・日本語の検査への一般化はしない。語: 指摘は「見直す手がかり」で、確定した誤りではない、という位置づけ
