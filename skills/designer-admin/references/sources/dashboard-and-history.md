# designer-admin 出典台帳: ダッシュボードと指標・歴史

`sources.md` から主題別に分けた出典台帳の一部（S160〜S193 の 34 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## ダッシュボードと指標

### S160 Cloudscape（AWS） patterns/general/service-dashboard/static-dashboard

> The objective of the content on a dashboard page is to provide information that can be consumed quickly, with minimum interactions or cognitive processing. Users should glance at the dashboard and immediately see answers to questions.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/general/service-dashboard/static-dashboard/
- URL（原稿）: https://cloudscape.design/patterns/general/service-dashboard/static-dashboard/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ダッシュボードの目的は『一目で答えが分かる』こと。続いて、Highlight・Focus・Usage across devices・Frequency・Context の 5 つの問いで内容を決める。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: ダッシュボード,取捨

### S161 Cloudscape（AWS） patterns/general/service-dashboard/static-dashboard

> Cognitive best practices consider seven (plus or minus two) as the number of images a brain can comprehend in one time. Consider seven as the limit number for data representation in your dashboard, as well as of items within a list or a graph.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/general/service-dashboard/static-dashboard/
- URL（原稿）: https://cloudscape.design/patterns/general/service-dashboard/static-dashboard/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 『7 つまで』の根拠は一般的な認知の知見とだけ述べ、出典を示さない。7±2 は短期記憶の容量に関する知見で、画面の要素数の上限としての適用は一般に疑問視されている（この台帳の外の見解）。antd も『5〜9』を挙げる。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: ダッシュボード,数値,取捨

### S162 Cloudscape（AWS） patterns/general/service-dashboard/dashboard-items

> Don't combine more than two different types of data visualization. This creates clutter and visual noise that can distract your users from achieving their goal.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/general/service-dashboard/dashboard-items/
- URL（原稿）: https://cloudscape.design/patterns/general/service-dashboard/dashboard-items/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 つのダッシュボード項目に混ぜる表現は 2 種類まで（表・図・一覧の三つ混ぜは不可）。長いログ一覧は別ページへ。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: ダッシュボード,数値,取捨

### S163 Carbon（IBM） index.mdx

> According to research conducted by Human Factors International, white space increases comprehension by almost 20 percent.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/data-visualization/dashboards
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/data-visualization/dashboards/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 余白が理解を約 20% 上げるという主張。Carbon は第三者の調査（Human Factors International）を挙げるだけで、本台帳は原典を未確認。数値は引かない（使うなら『Carbon がそう述べる』に限る）。
- ライセンス: carbon-website: Apache-2.0
- タグ: ダッシュボード,数値,要注意

### S164 PatternFly（Red Hat） dashboard.md

> Each card should be designed to convey a single metric or a group of closely related metrics.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/patterns/dashboard/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/patterns/dashboard/dashboard.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ダッシュボードはカードと配置の 2 要素。カード 1 枚は 1 指標か密接な指標群。標準型: 集計状態・傾向・利用率・詳細・イベント。
- ライセンス: patternfly-org: MIT
- タグ: ダッシュボード

### S165 PatternFly（Red Hat） dashboard.md

> Counts the number of items that are reporting exceptions (errors, warnings, or other conditions). Only include non-zero items.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/patterns/dashboard/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/patterns/dashboard/dashboard.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 集計状態カードでは『異常のある項目だけ』件数を出し、0 件の項目は出さない。出さない情報の決め方の明文化。
- ライセンス: patternfly-org: MIT
- タグ: ダッシュボード,状態,取捨

### S166 GitLab Pajamas dashboards.md

> Limit a dashboard panel to one visualization for better UI scalability and easier configuration.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/patterns/dashboards
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/patterns/dashboards.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 パネル 1 可視化。フィルターも出しすぎない（Limit filtering）。パネルが固定の期間を使うときは、その期間をパネル見出しの下に明示する。
- ライセンス: design.gitlab.com: MIT
- タグ: ダッシュボード,取捨

### S167 Ant Design visualization-page.en-US.md

> Try to highlight the primary information by placing it first on a screen. Limit the sum of modules to 5-9 to avoid information overload.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://ant.design/docs/spec/visualization-page/
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/615d1baef4a4d3197bd611651e6415d15d8bb4ca/docs/spec/visualization-page.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 画面内のモジュールは 5〜9 個（数値は antd の目安で根拠の記載なし）。ワークベンチでも日常業務のモジュールを 5〜9 個とする。
- ライセンス: ant-design: MIT
- タグ: ダッシュボード,数値,取捨

### S168 Stephen Few

> Any dashboard that fails to deliver the information that people need clearly and quickly will never be used, no matter how cute its gauges, meters, and traffic lights.

- 媒体・日付: Perceptual Edge「Common Pitfalls in Dashboard Design」（ProClarity 白書）, 2006-02
- URL: https://www.perceptualedge.com/articles/Whitepapers/Common_Pitfalls.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見栄えのよい部品より、必要な情報が早く明確に届くこと。白書の冒頭要約。（白書は ProClarity の著作権表示付き。短い引用のみ。13 の落とし穴の見出しは分析で要旨にする。）

### S169 Stephen Few

> to equate dashboards and portals is a misunderstanding that robs both of their unique character and contribution.

- 媒体・日付: Perceptual Edge「Dashboard Confusion」, 2004-03-20
- URL: https://www.perceptualedge.com/articles/ie/dashboard_confusion.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ダッシュボードとポータルの混同への批判。何でも載せる画面の原因の一つ。

### S170 Eric Ries

> The only metrics that entrepreneurs should invest energy in collecting are those that help them make decisions.

- 媒体・日付: 「Actionable Metrics」（Tim Ferriss のブログへの寄稿）, 2009-05-19
- URL: https://tim.blog/2009/05/19/vanity-metrics-vs-actionable-metrics/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 虚栄の指標（vanity metrics）の対概念。KPI タイルを「判断に使うか」で選ぶ根拠。

### S171 Eric Ries

> Unfortunately, most analytics packages are configured by default to provide mostly reports on vanity metrics.

- 媒体・日付: 「Actionable Metrics」（Tim Ferriss のブログへの寄稿）, 2009-05-19
- URL: https://tim.blog/2009/05/19/vanity-metrics-vs-actionable-metrics/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 既定の分析画面が虚栄の指標に偏る。ツールの初期ダッシュボードを疑う根拠。

## 歴史

### S172 Django 公式ドキュメント

> The admin’s recommended use is limited to an organization’s internal management tool. It’s not intended for building your entire front end around.

- 媒体・日付: Django 5.1 docs「The Django admin site」
- URL: https://docs.djangoproject.com/en/5.1/ref/contrib/admin/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自動生成の管理画面は社内の管理ツール止まり、という公式の位置づけ。

### S173 Django 公式ドキュメント

> If you need to provide a more process-centric interface that abstracts away the implementation details of database tables and fields, then it’s probably time to write your own views.

- 媒体・日付: Django 5.1 docs「The Django admin site」
- URL: https://docs.djangoproject.com/en/5.1/ref/contrib/admin/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: テーブルとフィールドを見せる画面（モデル中心）と、作業を中心にした画面（プロセス中心）を分ける。CRUD 自動生成への批判の根拠。

### S174 Django 公式ドキュメント

> Django grew from a very practical need: World Online, a newspaper web operation, is responsible for building intensive web applications on journalism deadlines.
>
> In summer 2005, World Online decided to open-source the resulting software, Django.

- 媒体・日付: Django 5.1 docs「FAQ: General」
- URL: https://docs.djangoproject.com/en/5.1/faq/general/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Django の出自（報道の現場の締切）と公開年（2005）。FAQ は admin の出自には触れていないので、admin の目的の根拠には使わない。

### S175 phpMyAdmin プロジェクト

> started to work on a PHP-based web front-end to MySQL in 1998

- 媒体・日付: phpMyAdmin「About」
- URL: https://www.phpmyadmin.net/about/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: DB をそのまま表で見て編集する Web の管理画面の初期例（1998）。

### S176 Dan Bricklin

> The idea for the electronic spreadsheet came to me while I was a student at the Harvard Business School, working on my MBA degree, in the spring of 1978.

- 媒体・日付: Bricklin.com「The Idea」
- URL: http://www.bricklin.com/history/saiidea.htm
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表計算の発想の一次証言（1978 年春）。

### S177 Wikipedia「VisiCalc」

> The Personal Software company began selling VisiCalc in mid-1979 for under US$100

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/VisiCalc
- 取得日: 2026-11-16
- 検証区分: R
- 備考: VisiCalc の発売年（1979）。年号の根拠にだけ使う。（Wikipedia は CC BY-SA 4.0。）

### S178 Wikipedia「Lotus 1-2-3」

> Lotus 1-2-3 was the state-of-the-art spreadsheet and the standard throughout the 1980s and into the early 1990s

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/Lotus_1-2-3
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 1980 年代の業務の標準が表計算だったこと。（Wikipedia は CC BY-SA 4.0。）

### S179 Wikipedia「IBM 3270」

> The 3270 series was designed to connect with mainframe computers, often at a remote location, using the technology then available in the early 1970s.

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/IBM_3270
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 端末の業務画面の制約（遠隔・当時の技術）。（Wikipedia は CC BY-SA 4.0。）

### S180 Wikipedia「IBM 3270」

> By ensuring the CPU is not interrupted at every keystroke, a 1970s-era IBM 3033 mainframe fitted with only 16 MB of main memory was able to support up to 17,500 3270 terminals under CICS

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/IBM_3270
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 1 キーごとに計算機を割り込ませない設計＝画面を一括で送る固定書式の理由。数値は Wikipedia の記述で、IBM の一次資料とは未照合。（Wikipedia は CC BY-SA 4.0。）

### S181 Wikipedia「Bloomberg Terminal」

> The terminal was released to market in December 1982.

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/Bloomberg_Terminal
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 金融端末の高密度画面の年号（1982）。（Wikipedia は CC BY-SA 4.0。）

### S182 Wikipedia「SAP R/3」

> SAP R/3 was officially launched on 6 July 1992.

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/SAP_R/3
- 取得日: 2026-11-16
- 検証区分: R
- 備考: クライアントサーバー型 ERP の年号（1992）。（Wikipedia は CC BY-SA 4.0。）

### S183 Chris Kanaracus（PCWorld 記者）

> SAP’s software is known for its role running many of the world’s largest companies, but not necessarily for its user-friendliness.

- 媒体・日付: PCWorld「SAP unveils "consumer-friendly" Fiori app suite」, 2013-05-15
- URL: https://www.pcworld.com/article/451866/sap-unveils-consumerfriendly-fiori-app-suite.html
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 記者の地の文。ERP が使いやすさで知られていなかった、という当時の評価。Fiori の発表年（2013）の根拠。SAP 自身の発言ではない。

### S184 Mark Otto

> Some of our early internal tools at Twitter lacked a refined and approachable design and we found it difficult to develop or iterate quickly.
> I worked with developers to identify our needs and then design them in the browser to create a consistent visual language and explore interactions.
> I took those same components from the internal tools project, and added them to a shared codebase (Bootstrap) to abstract and document them for other projects.

- 媒体・日付: A List Apart「Building Twitter Bootstrap」, 2012-01-17
- URL: https://alistapart.com/article/building-twitter-bootstrap/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Bootstrap の出発点は社内の分析・管理ツールの一貫性。後に管理テンプレートの定番の土台になる。

### S185 Mark Otto

> Back in early 2011, the two of us were just a couple of nerds working at Twitter

- 媒体・日付: Bootstrap blog「Ten Years of Bootstrap」, 2021-08-19
- URL: https://blog.getbootstrap.com/2021/08/19/ten/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 始まりの年を Otto は 2011 年初めと語る。他の資料には 2010 年中頃とするものがあり、食い違う（未検証・伝聞に記載）。公開日はこの記事の本文では確認していない。

### S186 Wikipedia「Material Design」

> Google announced the initial version of Material Design on June 25, 2014, at the 2014 Google I/O conference.

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/Material_Design
- 取得日: 2026-11-16
- 検証区分: R
- 備考: Material Design の発表（2014）。デザインシステムの時代の起点の一つ。（CC BY-SA 4.0。）

### S187 Ant Design チーム

> Ant Financial has a large number of enterprise-level products.

- 媒体・日付: Ant Design docs「Introduction」（リポジトリ内の原稿）
- URL: https://ant.design/docs/spec/introduce
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/3b7e2a704d8784a9b3379cd0550fb32d3307504b/docs/spec/introduce.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Ant Design の背景。企業向け製品が多数あり、共通の設計システムを作った。続く文（S188）で価値を 4 つとする。（ant-design/ant-design は MIT。照合原稿 https://raw.githubusercontent.com/ant-design/ant-design/3b7e2a704d8784a9b3379cd0550fb32d3307504b/docs/spec/introduce.en-US.md（コミット 3b7e2a7）。）

### S188 Ant Design チーム

> builds a design system for enterprise products based on four design values of Natural, Certain, Meaningful, and Growing

- 媒体・日付: Ant Design docs「Introduction」（リポジトリ内の原稿）
- URL: https://ant.design/docs/spec/introduce
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/3b7e2a704d8784a9b3379cd0550fb32d3307504b/docs/spec/introduce.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Ant Design の価値 4 つ（自然・確実・意味のある・成長）の原文。（ant-design/ant-design は MIT。照合原稿 https://raw.githubusercontent.com/ant-design/ant-design/3b7e2a704d8784a9b3379cd0550fb32d3307504b/docs/spec/introduce.en-US.md（コミット 3b7e2a7）。）

### S189 Bloomberg UX チーム（ブログ）

> Information overload? That’s kind of the idea.

- 媒体・日付: Bloomberg UX blog「Relaunching Launchpad: Disguising a UX Revolution within an Evolution」, 2017-11-10
- URL: https://www.bloomberg.com/ux/2017/11/10/relaunching-launchpad-disguising-ux-revolution-within-evolution/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Bloomberg 社自身が、高密度は意図だと述べる文（Launchpad の「一目で分かる大量の情報」の節）。原ページは自動取得が 403。2018-03-11 の Wayback Machine の保存コピー本文で照合した。（保存コピー: https://web.archive.org/web/20180311070656/https://www.bloomberg.com/ux/2017/11/10/relaunching-launchpad-disguising-ux-revolution-within-evolution/）

### S190 Bloomberg UX チーム（ブログ）

> Any abrupt change to the user interface can dramatically disrupt their workflows and how they do business.

- 媒体・日付: 同上（S189）
- URL: https://www.bloomberg.com/ux/2017/11/10/relaunching-launchpad-disguising-ux-revolution-within-evolution/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 熟練者の業務画面は、急な変更が仕事を止める。徐々に変えるという方針の理由。保存コピーで照合（S189 と同じ）。（保存コピー: https://web.archive.org/web/20180311070656/https://www.bloomberg.com/ux/2017/11/10/relaunching-launchpad-disguising-ux-revolution-within-evolution/）

### S191 Eddie Ishak（Bloomberg の UX Design / Product チーム長。ブログ内の発言）

> Too slow, and it feels like even a brand new app is stuck in the past. Too fast, and it feels like change is happening without merit

- 媒体・日付: 同上（S189）
- URL: https://www.bloomberg.com/ux/2017/11/10/relaunching-launchpad-disguising-ux-revolution-within-evolution/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Bloomberg のブログが Ishak の発言として載せた文。UI の枠組みを進化させる速さの釣り合い。保存コピーで照合。ブログが書き起こした発言で、本人の別の媒体での確認はない。（保存コピー: https://web.archive.org/web/20180311070656/https://www.bloomberg.com/ux/2017/11/10/relaunching-launchpad-disguising-ux-revolution-within-evolution/）

### S192 Wikipedia「IBM 3270」

> introduced by IBM in 1971

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/IBM_3270
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 3270 の導入年（1971）。（CC BY-SA 4.0。）

### S193 Wikipedia「Microsoft Excel」

> the software was officially released for sale on September 30, 1985

- 媒体・日付: Wikipedia（地の文）
- URL: https://en.wikipedia.org/wiki/Microsoft_Excel
- 取得日: 2026-11-16
- 検証区分: R
- 備考: Mac 版 Excel の発売（1985）。表計算の業務画面の型の継承。（CC BY-SA 4.0。）
