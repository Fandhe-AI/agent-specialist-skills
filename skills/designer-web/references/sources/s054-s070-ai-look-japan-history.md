# designer-web 出典台帳: AI の提供元の文書・AI 製の見た目への批判・写真の視線計測・日本語圏の実務・歴史（S54〜S70）

[sources.md](../sources.md) から分けた台帳の一部。S54〜S70 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S54 AI の提供元の公開文書「frontend-design」（公開リポジトリの設計指針。Apache License 2.0）

> For calibration, AI-generated design right now clusters around some traits: 1. a warm cream background (near #F4F1EA) with a high-contrast serif display and a terracotta or warm-clay accent

> Where the brief pins down a visual direction, follow it exactly — the brief's own words always win, including when it asks for one of these looks.

> 2. a near-black background with a single bright acid-green or vermilion accent;

> 3. a broadsheet-style layout with hairline rules, zero border-radius, and dense newspaper-like columns;

> 4. the SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each, and gradient washes as decoration;

> 5. template chrome that appears whatever the subject: a tracked-out ALL-CAPS eyebrow label above every heading; meta strings joined with middle dots ('A · B · C'); labels built as 'WORD — fragment' with a spaced em dash; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small data labels; a '→' appended to link and button text.

> All traits are legitimate for some briefs, but they are defaults rather than choices, and they appear regardless of subject.

- 媒体・日付: AI の提供元の公開リポジトリ（main ブランチの取得時点。URL 参照）。時点情報
- URL: https://raw.githubusercontent.com/anthropics/skills/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 生成 AI の出力が偏りがちな見た目を、AI の提供元自身が列挙した文書（cream 背景＋セリフ＋テラコッタ、黒背景＋蛍光緑、新聞風の罫線、SaaS 風カード、テンプレ的な飾り）。『right now』の時点情報で、数か月で変わる。『温かい cream 背景＋セリフ＋テラコッタ』という、人の手触りを狙いがちな様式も、AI の出力が偏る様式の第 1 項に挙げられている。回避策がすぐ次の定型になるという観察は、本台帳では裏づけを取得していない（本 skill の整理（推測）として扱う）。LICENSE は Apache 2.0（取得して確認）。原文の語はツール固有名を含まないので、本 skill の本文には要旨で使う。URL は main ではなく、取得日時点でこのファイルを最後に変えたコミットに固定した。再取得したら、差分を人が確認してから台帳へ反映する。追記行: 偏りの列挙の 2・3・4・5 項（5 項は全文）と、定型は『選択でなく既定値』という文の逐語（2 つ目以降）。1 つ目の引用の続き・別の位置の文

### S55 AI の提供元の公開文書「frontend-design」（同上。制作の進め方）

> Spend your boldness in one place. Let one element be the memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief.

> fade-and-slide-up entrances on each section and hover transitions on every card are the generic default and read as AI-generated.

> The subject's industry, subject matter, materials, and vernacular are where distinctive visual choices come from

> Typography carries the personality of the page.

> Then review that plan against the brief before building: if any part of it reads like the generic default you would produce for any similar page (work through a similar prompt to see if you arrive somewhere similar) rather than a choice made for this specific brief — revise that part, say what you changed and why.

> Build to a quality floor without announcing it: responsive down to mobile, visible keyboard focus, reduced motion respected, visually accessible, harmonious color palettes.

- 媒体・日付: AI の提供元の公開リポジトリ（取得時点。URL 参照）。時点情報
- URL: https://raw.githubusercontent.com/anthropics/skills/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 『大胆さは 1 か所に使う』『全セクションのフェードインと全カードのホバーは定型』『被写体の業界・素材・言い回しが、独自の見た目の出どころ』『書体がページの人格を運ぶ』『作る前に、方針が同種の依頼で誰でも出す既定の案になっていないかを見直し、変えた点と理由を言う』という指針。Lusion の実例（S20）と同型の考え方。品質の下限として、モバイル対応・キーボードフォーカス・reduced motion・アクセシブルな配色を挙げる（同ファイル）。URL は main ではなく、取得日時点でこのファイルを最後に変えたコミットに固定した。再取得したら、差分を人が確認してから台帳へ反映する。追記行: 品質の下限の列挙の逐語（2 つ目）

### S56 Alan West（DEV Community）「Why Every AI-Built Website Looks the Same (Blame Tailwind’s Indigo-500)」

> Open three tabs of AI-generated landing pages. Any three. I guarantee at least two of them have a purple gradient, Inter font, rounded cards with subtle shadows, and three feature boxes with icons arranged in a grid.

- 媒体・日付: DEV Community, 2026-03-25（メタデータの公開日。3 月 29 日に編集）
- URL: https://dev.to/alanwest/why-every-ai-built-website-looks-the-same-blame-tailwinds-indigo-500-3h2p
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 『AI 製サイトが似る』という体感を、紫グラデーション・Inter・角丸カード・3 列アイコンのグリッドで具体化した記事。原因を Tailwind UI の bg-indigo-500 に帰す説（Adam Wathan の 2025 年 8 月の投稿とされる）は、この記事の記述で、投稿本体は X が取得できず未確認（[unverified-and-limits.md](unverified-and-limits.md) の一覧）。体感の記述で、頻度の測定は無い

### S57 prg.sh「Why Your AI Keeps Building the Same Purple Gradient Website」

> You’re getting the median of every Tailwind CSS tutorial scraped from GitHub between 2019 and 2024. And that median is purple.

- 媒体・日付: prg.sh（個人ブログ）, 2025-10-26
- URL: https://prg.sh/ramblings/Why-Your-AI-Keeps-Building-the-Same-Purple-Gradient-Website
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 生成 AI に『ランディングページを作れ』と制約なしで頼むと、出力が『学習データの中央値』になる、という説明（原文は特定の製品名を挙げる。台帳では製品名を省いた）。原因論は筆者の推論で、学習データの調査は無い。具体的な制約（目的・対象・トーン・色・書体）を与えないと中央値になる、という実務の示唆としては、他の文書（S54・S55）と整合する

### S58 Jocelyn Lecamus（Utsubo）「The ‘Built with AI’ Tell: 12 Signals That Drop Trust in 2026」

> The most expensive tell isn't ugliness—it's sameness: looking like every other AI site erases the differentiation you're paying to establish

- 媒体・日付: Utsubo（Web 制作スタジオ）のブログ, 2026-06-23
- URL: https://www.utsubo.com/blog/built-with-ai-trust-signals-2026
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 制作会社が自社の受注につなげる文脈で書いた、AI 製の見た目の指標 12 件。『似ていること』が最大の損失、という主張。利害（カスタム制作の営業）がある。本文は、訪問者が信頼を判断するまでの時間に関する研究を引くが、原典は取得できず未検証（[unverified-and-limits.md](unverified-and-limits.md) の一覧）

### S59 Jeff Humble（The Fountain Institute）「7 Signs a UI Has Been Vibe Coded (And How to Avoid Them)」

> These patterns aren't random. They're statistical artifacts from the model's training data, the visual equivalent of autocomplete.

- 媒体・日付: The Fountain Institute（UX 教育の会社）, 2026-04-24（メタデータの公開日）
- URL: https://www.thefountaininstitute.com/blog/signs-vibe-coded-ui
- 取得日: 2026-11-15
- 検証区分: C
- 備考: AI 製 UI の特徴を 7 つにまとめた記事。『学習データの統計的な産物』という説明は筆者の推論。実務として『デザイン判断をせず出力をそのまま出荷する』ことが問題だとしており、AI の使用そのものを否定していない

### S60 Jakob Nielsen（NN/g）「Photos as Web Content」

> Our eyetracking studies have documented a dramatic gap in how users approach website images: Some types of pictures are completely ignored.

> Photos of products and real people (as opposed to stock photos of models) often fall into this category.

> This is typically the case for big feel-good images that are purely decorative. Other types of pictures are treated as important content and scrutinized.

- 媒体・日付: Nielsen Norman Group, 2010-10-31（2026-08-13 に再確認）
- URL: https://www.nngroup.com/articles/photos-as-web-content/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 視線計測で、装飾目的の大きな写真は無視され、製品や実在の人物の写真は注視される、という NN/g の結果（2010 年・デスクトップ中心）。『感じのよい画像』を置くだけでは効かない、という写真選びの根拠。『Last reviewed Aug. 13, 2026』と書かれるが、実験は 2010 年のもの。追記行: 装飾の大きな画像と、精読される画像の区別の逐語（2 つ目）。原文は、製品・実在の人の写真が後者の例だと述べる

### S61 モノサス（制作会社）「この会社で働きたくなる、採用サイトのつくりかた 第 3 回 デザインイメージの伝え方」

> とにかく、数多く見ることです。多い分には構いませんので、最低30サイトを目標に見てください。

> 気に入ったサイトを3つほど選び、そのサイトのなにが好きなのか、良いと思った点はなにか、を書き出します。

- 媒体・日付: モノサスのマガジン, 2016-09-02
- URL: https://www.monosus.co.jp/magazine/m47tfwzsgormcunr2gqo7980
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 制作会社の担当者が、発注側に向けて『デザインのイメージを制作会社に伝える準備』を説明した記事（採用サイト向け）。参考サイトを最低 30 見て、好きな 3 つの理由（配色・写真・動き）を書き出す、という手順。『最低 30』は本記事の目安で、研究の裏づけは書かれていない

### S62 モノサス（同上。トンマナと動き）

> キャッチコピーが「挑戦」「戦え」「求む！◯◯人」のような強めのメッセージであれば、必然的にデザインもハードで、尖ったデザインになってきますし

> 伝えたい内容（文章、メッセージ）と、見た目があっているかを再確認する必要があります。

- 媒体・日付: モノサスのマガジン, 2016-09-02
- URL: https://www.monosus.co.jp/magazine/m47tfwzsgormcunr2gqo7980
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 言葉の調子と見た目の調子を揃える、というトンマナ（トーン＆マナー）の考え方。動き（横スライド・パララックス・固定）の希望も早めに伝える、とも書く。記事の公開は 2016 年で、挙げる流行（パララックス）は当時のもの

### S63 サングローブ（Web マーケティング情報メディア）「デザインの提案の仕方について」

> デザインをアピールする際に気を付けたいのが、主観を前面に出さないことです。

> 残念ながら、個性やテイストを打ち出した自分本位のデザインは得てしてアピールが逆効果になります。

- 媒体・日付: SUNGROVE, 公開 2020-09-25・最終更新 2024-03-27
- URL: https://www.sungrove.co.jp/design-proposal/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 提案の場で『デザイナーの主観』を前に出さず、ヒアリングの内容に根ざして説明する、という日本の実務の助言。AD が個性を打ち出す立場（S03・S04）と緊張関係にある。記事は Web マーケティング情報メディアのもので、制作会社の自社運用の記録ではない

### S64 サングローブ（同上。提案の流れ）

> まずデザインにどのような役割を持たせればよいのかを考え、わかりやすく定義づけることが大事です。

> ターゲットが定まれば、テーマと与えたい印象を設定します。

- 媒体・日付: SUNGROVE, 最終更新 2024-03-27
- URL: https://www.sungrove.co.jp/design-proposal/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 役割 → ターゲット → テーマと与えたい印象、の順に決めるという提案の流れ。Hay（S03）の『概念から入る』と順序が近い。一般論で、事例の裏づけは書かれていない

### S65 Sonicmoov Lab「デザインコンセプトの作り方とは？UXを向上させる言語化の手順と秘訣」（記事のメタデータ上の著者は Studio.Design だが未確認）

> ビジュアルの議論を進める前に、強固な軸となる「デザインコンセプト」を固めることがプロジェクト成功への一番の近道です。

> デザインテーマ： コンセプトをビジュアルに落とし込むための「レトロ」「先進的」といった具体的な世界観やトーン。

- 媒体・日付: lab.sonicmoov.com（JSON-LD の datePublished による）, 2026-07-17
- URL: https://lab.sonicmoov.com/posts/design-concept-ux
- 取得日: 2026-11-15
- 検証区分: R
- 備考: コンセプト（誰にどんな体験価値を届けるか）とデザインテーマ（世界観・トーン）を分ける説明。本文は JSON-LD の articleBody に入っており、通常の表示本文としては取得していない（照合は生の取得物で行った）。JSON-LD の author は『Studio.Design』（twitter.com/studio）で、画像の保管先名も studio-design-asset-files。サイト作成基盤の既定メタデータの可能性があり、著者・執筆会社は確認できていない（サイト名は Sonicmoov Lab）。制作会社の実務の記録ではなく解説記事（R）

### S66 Jonathan Weeks（Mitsue-Links）「Differences in Japanese Design: Online Hotel Platforms」

> One of the often cited reasons for this is that Japanese consumers prefer being able to see as much information as possible.

> While this is probably an overgeneralization, information clutter isn't going anywhere anytime soon.

- 媒体・日付: Mitsue-Links（日本の UX 調査会社）の英語ブログ, 2017-07-28
- URL: https://www.mitsue.co.jp/english/global_ux/blog/201707/28_0200.html
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 日本のサイトの情報の多さの理由としてよく挙がる説を紹介し、筆者自身が『おそらく一般化しすぎ』と留保する記事。『日本は情報が多い見た目を好む』を事実として使わない根拠。筆者は UX マーケティング担当の署名で、調査データは無い

### S67 Forbes JAPAN（Web-News 名義。NEXER・くまWEB の調査の紹介）

> それによると、およそ8割の人が見づらいホームページに遭遇していた。

> ホームページの運営者は、とかく情報を詰め込みたがる。

- 媒体・日付: Forbes JAPAN, 2024-10-06
- URL: https://forbesjapan.com/articles/detail/74088
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 自分でホームページを作った経験のある男女 601 人への調査（NEXER・くまWEB）の紹介。約 8 割が『見づらい』サイトに遭遇、約 7 割は『見やすい』サイトも知っていて、キーワードは『シンプル』。後半の『運営者は詰め込みたがる』は記者の見解（R）。調査の質問設計・標本の偏りは取得していない

### S68 Adobe「Flash & the Future of Interactive Content」

> Specifically, we will stop updating and distributing the Flash Player at the end of 2020

> But as open standards like HTML5, WebGL and WebAssembly have matured over the past several years, most now provide many of the capabilities and functionalities that plugins pioneered

- 媒体・日付: Adobe ブログ, 2017-07-25
- URL: https://blog.adobe.com/en/publish/2017/07/25/adobe-flash-update
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Flash Player の更新・配布を 2020 年末で終える、という公式発表（HTML5・WebGL・WebAssembly の成熟が理由と書く）。見た目の様式の歴史では、Flash 的な演出が標準技術に置き換わった時期の根拠。2010 年の Jobs『Thoughts on Flash』の本文は取得できず未確認。追記行: 終了の理由（標準技術の成熟）の逐語（2 つ目）

### S69 ギズモード・ジャパン（原文 Gizmodo US の Sam Rutherford 記事の翻訳。訳者 そうこ）「本当の本当にサヨウナラ。Flashが年内いっぱいで本当の本当に終了へ」

> Flashがインターネットを席巻した時代があったのです。

- 媒体・日付: ギズモード・ジャパン, 2020-06-18
- URL: https://www.gizmodo.jp/article/rip-flash/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 日本のメディアが Flash の終了と、その時代（90 年代〜2000 年代前半）を振り返る記事。記者・訳者の地の文（R）。日本の制作会社の演出の歴史としての裏づけにはならない（日本の Flash サイト群の話は先行検索の要約のみ、末尾の一覧）

### S70 Dave Shea「CSS Zen Garden — About」

> Who created this? Dave Shea, a designer from Vancouver, Canada.

> And so the widespread perception of CSS was as a language capable only of boxy and boring design.

> Inspired by each of these ideas, I developed this site with the goal of being a collaborative gallery that could show what CSS could accomplish.

> kept using the hacky table layouts and font tags that typified web development in the late 90’s. The industry stagnated, and by 2003 CSS still wasn’t being using beyond controlling basic fonts and colours.

- 媒体・日付: csszengarden.com, 取得時点（創設 2003 年。ページ本文は『20 年後』の振り返り）
- URL: https://csszengarden.com/pages/about/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2003 年に『CSS だけで見た目を差し替える』ギャラリーとして作られた経緯の振り返り。『CSS は箱型で退屈な設計の言語』という当時の認識に対し、実演で示した、と書く。表組・font タグで作る 90 年代後半の制作から CSS へ移る時期の一次の記述。作者は同ページの『Who created this?』の節で Dave Shea（バンクーバーの designer）と書かれる（1 つ目の引用）。ページは 2026 年の著作権表記で、本文の振り返りは『20 年後』の立場の記述。追記行: 90 年代後半の作り方と 2003 年ごろの CSS の使われ方の逐語（2 つ目。原文の綴り being using のまま）
