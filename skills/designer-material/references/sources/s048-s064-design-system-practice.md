# designer-material 出典台帳: デザインシステム論と運用（S48〜S64）

[sources.md](../sources.md) から分けた台帳の一部。S48〜S64 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S48 Brad Frost『Atomic Design』第 2 章（Atomic Design Methodology）

> Atomic design is not a linear process, but rather a mental model to help us think of our user interfaces as both a cohesive whole and a collection of parts at the same time.

> The five stages of atomic design are: Atoms Molecules Organisms Templates Pages

- 媒体・日付: 2016（書籍。Web 版は無料公開。©2016 Brad Frost）
- URL: https://atomicdesign.bradfrost.com/chapter-2/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 原子・分子・生体・テンプレート・ページの 5 段階（2 番目の引用）は「直線的な工程ではなく、全体と部分を同時に見るための思考モデル」（1 番目の引用）。書籍は ©2016 Brad Frost（全文は Web で無料公開）で、再配布の許諾表示は確認できていないので、引用は短くとどめる。

### S49 Brad Frost『Atomic Design』第 4 章（The Atomic Workflow）「interface inventory」

> An interface inventory is a comprehensive collection of the bits and pieces that make up your user interface.

> it’s absolutely essential to get all members of the team to experience the pain of an inconsistent UI for them to start thinking systematically

- 媒体・日付: 2016
- URL: https://atomicdesign.bradfrost.com/chapter-4/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: UI の部品を棚卸しするインターフェースインベントリ（スクリーンショットで集めて分類）。全職種の参加を求める手順。既存の不揃いな UI をシステム化する移行計画の最初の一歩に使える。

### S50 Brad Frost『Atomic Design』第 5 章（Maintaining Design Systems）

> There’s a very real risk that a style guide will end up in the trash can right alongside all the PSDs, PDFs and those other static artifacts of the design process.

> Creating a clear governance plan is essential for making sure your design system can adapt and thrive as time goes on.

- 媒体・日付: 2016
- URL: https://atomicdesign.bradfrost.com/chapter-5/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: スタイルガイドを作って終わりにする失敗と、変更の扱い（ガバナンス）の必要。

### S51 Brad Frost『Atomic Design』第 5 章（ガバナンスの問い）

> What happens when an existing pattern doesn’t quite work for a specific application? Does the pattern get modified? Do you recommend using a different pattern? Does a new pattern need creating?

> How are old patterns retired?

> Who approves changes to the design system?

- 媒体・日付: 2016
- URL: https://atomicdesign.bradfrost.com/chapter-5/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ガバナンス戦略は変更の扱いの問いに答えることから始まる、として並べた一連の問いのうち、既存パターンが合わないとき・新規要望・廃止・承認者を引いた（章にはほかに、バグ、文書の担当、変更の配信、周知の問いも並ぶ。引用外）。運用ルールの項目立てに使える。

### S52 Nathan Curtis（Brad Frost『Atomic Design』第 5 章に引用）

> A style guide is an artifact of design process. A design system is a living, funded product with a roadmap & backlog, serving an ecosystem.

- 媒体・日付: 2016（書籍内の引用。Curtis の原典の日付・媒体は未確認）
- URL: https://atomicdesign.bradfrost.com/chapter-5/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Curtis の言葉を Frost が引いたもの（孫引き）。「デザインシステムはロードマップとバックログを持つ、資金のある生きた製品」という定式。原典は未確認なので、Curtis 本人の発言としては B。

### S53 Dave Rupert（Brad Frost『Atomic Design』第 1 章の言及）

> it’s not necessarily about using Bootstrap for every client, but rather creating “tiny Bootstraps for every client.”

- 媒体・日付: 2016（書籍内の引用）
- URL: https://atomicdesign.bradfrost.com/chapter-1/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Rupert の発言を Frost が言い換えて引いたもの。既製フレームワークを使うのではなく、案件ごとの小さなシステムをつくる、という考え方。原典は未確認。

### S54 Brad Frost『Atomic Design』第 1 章（Designing Systems）

> Pattern libraries, also known as front-end style guides, UI libraries, or component libraries, are quickly becoming a cornerstone of modern interface design.

- 媒体・日付: 2016（書籍）
- URL: https://atomicdesign.bradfrost.com/chapter-1/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: パターンライブラリ（別名: フロントエンドのスタイルガイド・UI ライブラリ・コンポーネントライブラリ）が 2010 年代半ばに設計の中心になりつつあった、という Frost の観察。用語が複数あること自体が、「スタイルガイド → パターンライブラリ → デザインシステム」の呼び名の揺れの証拠になる。

### S55 Brad Frost「Design System Frictions」

> It's important to find the place on this spectrum that imposes enough constraints to avoid complete chaos, but also provides teams enough flexibility to be creative and effectively solve problems for users.

> A design system needs to provide a comprehensive set of components for teams to build products, but not so many that will overwhelm everyone, bog down performance, and make the system unwieldy.

- 媒体・日付: 2017-11-11
- URL: https://bradfrost.com/blog/post/design-system-frictions/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: デザインシステムは混沌と厳格の間のどこかに位置を決める、という 1 つ目の摩擦。厳格すぎれば創造性を損なうと Frost 自身が書く。画一化批判への推進側の公式な認識として使える。

### S56 Brad Frost（Storybook の記事内の発言）

> Chores suck, so teams eventually stop updating reference documentation. Once the documentation ceases to reflect the reality of the product, the effort is dead in the water.

> But a majority of design systems ended up imploding. According to the 2021 Design Systems Survey, only 40% of the systems were successful.

- 媒体・日付: 2022-06-02
- URL: https://storybook.js.org/blog/why-most-design-systems-implode/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Storybook（ベンダー）のブログ記事が Frost の発言として引いたもの（1 番目の引用）。2 番目の引用は Storybook の筆者の地の文で、Frost の発言ではない。記事は「大半のデザインシステムが崩壊した」「成功は 40%」と書くが、これは Sparkbox 調査の読み違い（S58 の備考）。その記述は引用しない。

### S57 Brad Frost（Smashing Magazine のインタビュー）

> Any project could benefit from solid component-based design and development.

> Do you need this big glossy website (like a material.io or lightning design system with a bunch of design principles and a bunch of documentation and stuff)”? Probably not, for those smaller sites, and that’s fine.

- 媒体・日付: 2019-06（インタビュー記事。URL の年月）
- URL: https://www.smashingmagazine.com/2019/06/building-design-systems-interview-brad-frost/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Q&A の形の記事内の発言。小さい案件でも部品ベースの設計・開発に利益がある、という立場。同じ発言で、material.io や Lightning Design System ほどの大きなサイトは小さな案件には要らない（Probably not）とも述べる。

### S58 Sparkbox「Design Systems Survey 2021」

> Almost 40% of systems were successful or very successful

> Not successful 4 % Slightly successful 19 % Moderately successful 38 % Successful 31 % Very successful 8 %

> Fig 2.1 Responses: 159

- 媒体・日付: 2021
- URL: https://designsystemssurvey.seesparkbox.com/2021/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 社内デザインシステムの回答者（159 件）による自己評価の分布。「successful」と「very successful」を足して 39%、「moderately」が 38%。自己評価で、客観指標ではない。Storybook の記事の「成功は 40%、大半が崩壊」は、この調査の言い換えとしては強すぎる（本 skill の注記）。

### S59 Dan Mall「In Search of a Better Design System Metric than Adoption」

> design system adoption doesn’t indicate success.

> How early does a feature team invite, involve, and/or include the design system team in their work?

> I’ve met with plenty of teams that have 90%–100% adoption of their design systems but still experience the same inefficiencies and inconsistencies in product and process that they had prior to adopting the design system.

> My anecdotal data shows that the earlier a feature team involves the design system team, the more successful the design system is

- 媒体・日付: 2023-07-29（本文は Wayback 2026-01-02 の保存コピー。取得時点で元 URL は 404）
- URL: https://web.archive.org/web/20260102162123/https://danmall.com/posts/in-search-of-a-better-design-system-metric-than-adoption/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 採用率は遅行指標で成功を示さない、という批判と、先行指標としての「デザインシステムチームがどれだけ早く機能チームに呼ばれるか」。本人が「逸話的なデータ」と書く主張で、実証ではない。

### S60 Nathan Curtis「Team Models for Scaling a Design System」（Center Centre の再掲）

> Sun.com’s living style guide (we called it a component library, for the record).

> Overlords don’t scale.

> large organizations now embrace digital design at the scale of hundreds of designers

> You can’t legitimately tell them what to do anymore.

> modern design organizations are making their way from solitary teams making a library available or a centralized team serving disconnected products towards a more federated approach.

> Heck, Bootstrap itself is this model from the perspective of designers like me.

- 媒体・日付: 2015-09-17（Medium の初出。本文は Center Centre による再掲）
- URL: https://articles.centercentre.com/team_models/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: 原典（Medium）は Wayback の取得でも本文を得られなかったため、Center Centre による再掲の本文で照合した（B）。体制の 3 モデル（Solitary・Centralized・Federated）の出典。Sun.com の living style guide を振り返る回想も含む。引用では、筆者は「living style guide（we called it a component library, for the record）」と書き、当時の呼び名は component library だったとする。living style guide は後の言い方（引用の範囲に年は無い。コンポーネントライブラリの歴史の一例）。

### S61 Jina Anne「The Salesforce Team Model for Scaling a Design System」

> we’ve chosen to operate using a mix of Team Model #2 (Centralized) and Team Model #3 (Federated).

> a lightweight, versioned, and comprehensive visualization of all our visual Design Tokens and assets

- 媒体・日付: 2015-10-13（本文は Wayback 2025-08-31 の保存コピー）
- URL: https://web.archive.org/web/20250831095307/https://medium.com/salesforce-ux/the-salesforce-team-model-for-scaling-a-design-system-d89c2a2d404b
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Salesforce は Centralized と Federated の併用。同じ記事（2015-10-13 の公開日の記事）が、視覚的な「Design Tokens」と資産の可視化に言及する（2 番目の引用）。記事が Design Tokens という語を使ったことの根拠で、Lightning Design System の資料がそれを載せていたことや、用語の初出を示すものではない。

### S62 Therese Fessenden, NN/g「Design Systems 101」

> A design system is a complete set of standards intended to manage design at scale using reusable components and patterns.

> The 1976 NASA Graphics Standards Manual (NHB 1430.2) is an example of a thorough branding style guide.

> Creating and maintaining a design system is a time-intensive activity which requires a dedicated team.

> Design systems, unfortunately, are not a one-and-done solution.

> Design repositories can take many forms, but they often contain a style guide, a component library, and a pattern library.

- 媒体・日付: 2021-04-11（2026-08-27 に再確認とページに表示）
- URL: https://www.nngroup.com/articles/design-systems-101/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: NN/g による定義と、使わない理由（維持に専任チームが要る・一度で終わらない）。構成は style guide・component library・pattern library と、それを管理する人々、と同記事は整理する（3 つの名は 5 番目の引用）。style guide の古い例として 1976 年の NASA Graphics Standards Manual を挙げる。

### S63 Pascal Barry, UX Planet「Design Systems Are Bullsh*t」

> Design systems are a single point of failure, as they deliver the same components to multiple product and service touch points across an organisation.

> By attempting to catalogue and rationalise everything, the result of the design system is to atomise and codify a designer’s process in a way that makes it appear understandable and, worryingly, actionable by anyone regardless of their design competence.

- 媒体・日付: 2020-12-01（本文は Wayback 2025-07-16 の保存コピー）
- URL: https://web.archive.org/web/20250716191420/https://uxplanet.org/design-systems-are-bullsh-t-7ecdb795cc62?gi=410dfcbd2a49
- 取得日: 2026-11-15
- 検証区分: C
- 備考: デザインシステムそのものへの批判（単一障害点・設計の判断を部品の組み立てに還元する・スタートアップでは頻繁なリブランドで無駄になりうる）。筆者の意見で、実証はない。記事は Frost の IKEA の比喩なども批判の材料に引く。

### S64 Robin Rendle, CSS-Tricks（Brad Frost の言葉を引用）

> components living inside static design tools like Sketch isn’t itself a design system.

- 媒体・日付: 2018-02-15
- URL: https://css-tricks.com/sketch-library-not-design-system-redux/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Rendle が Frost の記事から引いた一文（孫引き。Frost の原典は未取得）。Sketch（現在なら Figma）のライブラリだけではデザインシステムではない、という整理。
