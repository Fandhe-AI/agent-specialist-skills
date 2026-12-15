# designer-admin 出典台帳: 表の中の図・比較・時間

`sources.md` から主題別に分けた出典台帳の一部（S066〜S092 の 27 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 表の中の図・比較・時間

### S066 Cloudscape（AWS） patterns/resource-management/view/table-view

> Restrain from incorporating graphics in tables.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/resource-management/view/table-view/
- URL（原稿）: https://cloudscape.design/patterns/resource-management/view/table-view/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表に図を入れるのは控える。図・画像・混在形式のデータはカード表示へ。（表の中の小さな図を勧める PatternFly の『Default spacing: 列にアイコンやチャート』との食い違いに注意。）
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,視覚化

### S067 Cloudscape（AWS） patterns/general/timestamps

> Since relative dates are easier to read, we recommend using them in most situations.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/general/timestamps/
- URL（原稿）: https://cloudscape.design/patterns/general/timestamps/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 相対時刻を基本とし、絶対時刻は UTC オフセット付き（UTC 自身にも付ける）、月名・単位語は略さない。請求用途では課金単位の時間単位に合わせる。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 時間

### S068 GitLab Pajamas dashboards.md

> Display trends and a comparison over time, not just a current snapshot.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/patterns/dashboards
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/patterns/dashboards.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Show progression: 現在値だけでなく傾向と期間比較を出す。ほかに、階層的に（上に概要・下に詳細）、会議で共有できる見た目（スクリーンショットに耐える）、頻繁に探す値を目立たせる、を挙げる。
- ライセンス: design.gitlab.com: MIT
- タグ: ダッシュボード,比較,時間

### S069 Ant Design data-format.en-US.md

> In the console platform, relative time is generally used for message and notification.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://ant.design/docs/spec/data-format/
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/615d1baef4a4d3197bd611651e6415d15d8bb4ca/docs/spec/data-format.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 相対時刻は『たった今』『N 分前』『N 時間前』、24 時間超は MM-DD HH:MM、1 年超は YYYY-MM-DD HH:MM。絶対時刻は精度が要る場面向け。
- ライセンス: ant-design: MIT
- タグ: 時間

### S070 PatternFly（Red Hat） sparkline-chart（表・報告・ダッシュボード）

> Sparklines are commonly used in tables, reports, and dashboards.
>
> We recommend using sparklines alone without an axis and placing the name of the item being visualized underneath the chart.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/components/charts/sparkline-chart/design-guidelines
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/components/charts/sparkline-chart/sparkline-chart.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の中に小さな推移の図を置くことを、デザインシステムが明示している例。軸なしで、対象の名前を図の下か左に置く。
- ライセンス: patternfly-org: MIT
- タグ: 表の中の図,sparkline

### S071 Primer（GitHub） progress-bar

> A progress bar is a simple chart that can be used to show how complete something is, or visualize parts that make up a whole.
>
> Default to pairing the progress bar with text that explicitly shows the value(s) of the filled segment(s).

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/progress-bar/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/progress-bar.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 進捗バーは『完了度』と『全体の内訳』の小さな図。値の数字を併記するのが既定で、バーだけにしない。
- ライセンス: primer/design: MIT
- タグ: 表の中の図,進捗

### S072 GitLab Pajamas charts（sparkline）

> Sparkline charts give a quick indication of trend and a summary of the current value. They are particularly useful when space is limited.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/data-visualization/charts
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/data-visualization/charts.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: sparkline は推移の目安と現在値の要約。面積が限られるときに向く。
- ライセンス: design.gitlab.com: MIT
- タグ: 表の中の図,sparkline

### S073 GitLab Pajamas single-stat

> To display the same metric over a period of time (use a chart instead).
>
> A single stat with supplementary content, which renders below the value and above the description. The default slot accepts content such as a progress bar or a trend indicator.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/data-visualization/single-stat
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/data-visualization/single-stat.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 単一の数値カードは『時点の値』用で、期間を見せたいなら図を使う。数値の下に進捗バーや傾向の印を足せる。
- ライセンス: design.gitlab.com: MIT
- タグ: 比較,指標,推移

### S074 Page Laubheimer（Nielsen Norman Group）「Dashboards: Making Charts and Graphs Easier to Understand」

> Visualizations should leverage human cognition and use length and 2D position to communicate quantitative information quickly.
>
> Just below, this same dashboard uses the significantly better linear bullet charts (2) to communicate similar information (quantitative data along a range, with a target value identified).

- 媒体・日付: NN/g、取得 2026-11-16
- URL: https://www.nngroup.com/articles/dashboards-preattentive/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 量は長さと位置で見せる（データバー・棒の根拠）。ゲージより、目標値を持つ直線の bullet chart のほうが優れるとする。S059 は同じ記事の『色は大小の順序として知覚されない』の文。
- タグ: 表の中の図,比較,bullet

### S075 Stephen Few「Bullet Graph Design Specification」（比較の対象）

> bullet graphs support the comparison of the featured measure to one or more related measures (for example, a target or the same measure at some point in the past, such as a year ago)
>
> relate the featured measure to defined quantitative ranges that declare its qualitative state (for example, good, satisfactory, and poor)

- 媒体・日付: Perceptual Edge、改訂 2013-10-10。取得 2026-11-16
- URL: http://www.perceptualedge.com/articles/misc/Bullet_Graph_Design_Spec.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: bullet graph は実績を『目標』『前年同期』の比較値と、良・可・不良の帯に重ねる。前期比・目標比を 1 つの小さな図で出す設計の一次の出典。
- タグ: 比較,目標,bullet

### S076 Edward Tufte

> A sparkline is a small intense, simple, word-sized graphic with typographic resolution.

- 媒体・日付: edwardtufte.com フォーラム「Sparkline theory and practice」、Tufte の投稿 2004-05-27
- URL: https://www.edwardtufte.com/notebook/sparkline-theory-and-practice-edward-tufte/
- URL（原稿）: https://web.archive.org/web/20261031125214/https://www.edwardtufte.com/notebook/sparkline-theory-and-practice-edward-tufte/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-dataviz S01。表の中の小さな図（sparkline）の定義。元の備考: sparkline の定義。KPI 一覧の小さな推移に使う根拠

### S077 Edward Tufte

> Sparklines often get their quantitative scaling context from nearby words, numbers and graphics; sparklines are directly quantified by numbers on or near the sparkline itself.

- 媒体・日付: edwardtufte.com「Sparklines History by Tufte: 1324 to now」2016-09-22
- URL: https://www.edwardtufte.com/notebook/sparklines-history-by-tufte-1324-to-now/
- URL（原稿）: https://web.archive.org/web/20261029174641/https://www.edwardtufte.com/notebook/sparklines-history-by-tufte-1324-to-now/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-dataviz S08。sparkline の量は近くの数値が補う。一覧では数値列の隣に置く設計の根拠。元の備考: sparkline は目盛りの代わりに近くの数値で量を示す。KPI の隣に現在値を置く設計の根拠

### S078 Stephen Few

> A dashboard is a visual display of the most important information needed to achieve one or more objectives, consolidated and arranged on a single screen so the information can be monitored at a glance.

- 媒体・日付: Few「Common Pitfalls in Dashboard Design」2006-02（定義は 2004-03 の Intelligent Enterprise「Dashboard Confusion」の再掲と本文が述べる）
- URL: http://www.perceptualedge.com/articles/Whitepapers/Common_Pitfalls.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-dataviz S33。ダッシュボードは一画面で一目という定義。元の備考: ダッシュボードの定義。「一画面・一目」が要件

### S079 San Francisco Digital Services「Data Visualization Guide」Formatting tables（データバー）

> In general, don’t use data bars. Data bars within tables are typically difficult to ensure visibility for most users.
>
> If you do implement data bars, you will need to check the color contrast to ensure that the bar contrasts sufficiently with the background, and the data label contrasts sufficiently with the bar. This is difficult to do well.

- 媒体・日付: SF.gov のデータ可視化の指針（GitBook。最終更新は 2 年前と表示）、取得 2026-11-16
- URL: https://sfdigitalservices.gitbook.io/data-visualization-guide/accessibility/formatting-tables
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の中のデータバーを『原則使わない』とする、見つかった唯一の直接の出典。理由は視認性とコントラスト（棒と背景、数値ラベルと棒の両方）。市の公開サービス向けの指針で、Power BI のテンプレートが前提。同じ節に『空のセルを作らず 0 か欠測の説明を書く』『新しい日付を上に並べる』もある。
- ライセンス: GitBook のページで、ライセンス表示は見つからなかった（未確認）。短い逐語引用に限る
- タグ: 表の中の図,データバー,アクセシビリティ

### S080 Stephen Few「Effectively Communicating Numbers」（表とグラフの使い分け）

> Tables work best when the display will be used to look up individual values or the quantitative values must be precise. Graphs work best when the message you wish to communicate resides in the shape of the data (that is, in patterns, trends, and exceptions).
>
> Bars encode data in a way that emphasizes individual values powerfully.

- 媒体・日付: Perceptual Edge ホワイトペーパー（© 2005）、取得 2026-11-16
- URL: https://www.perceptualedge.com/articles/Whitepapers/Communicating_Numbers.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 『値を引く・正確な値が要る』なら表、『形（傾向・例外）が伝えたい』ならグラフ、という使い分けの一次の記述。表のセルに図を足す判断（探す用途か、傾向を見る用途か）の根拠になる。
- タグ: 表の中の図,表とグラフ

### S081 Stephen Few「Intelligent Design: Tableau の並べ替え」（table lens 風の列ごとの棒）

> This type of display allows you to place several quantitative variables, all related to a common categorical variable, side by side, using bars to encode the data in a way that makes simple multivariate comparisons and correlations easy to see.
>
> The purpose is not to compare the magnitudes of the values across the variables, which is not possible because their quantitative scales are not the same

- 媒体・日付: Perceptual Edge Visual Business Intelligence Newsletter（© 2007）、取得 2026-11-16
- URL: https://www.perceptualedge.com/articles/visual_business_intelligence/intelligent_design-tableau3.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 行（共通の項目）ごとに複数の量を並べた『列ごとの棒』は、列どうしの傾向や相関を見る用途。列どうしの大きさは、尺度が違うので比べられない。表の複数の数値列に棒を付けるときの前提（尺度をそろえるか、傾向だけを見せる）。
- タグ: 表の中の図,データバー,比較

### S082 Cole Nussbaumer Knaflic「how I improved the table」（Storytelling with Data）

> I could apply heatmapping (using relative intensity of color to indicate relative value) to just those two columns.
>
> As another approach, I could embed horizontal bar charts in place of the heatmapping.
>
> However, the specific comparison between % Accounts and % Revenue for a given tier is harder, since these bars aren’t aligned to a common baseline.

- 媒体・日付: Storytelling with Data ブログ 2019-10-29（本人のサイト。書籍 Let's Practice! からの抜粋）、取得 2026-11-16
- URL: https://www.storytellingwithdata.com/blog/2019/10/29/how-i-improved-the-table
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の注目させたい 2 列だけに、色の濃さ（ヒートマップ）か埋め込み棒を使う例。棒は 2 列の分布の形の違いが見えるが、同じ行の 2 つの量の比較は共通の基準線が無いので難しい。区分 A は本人のサイトの逐語照合。ブログで、効果の実験は無い。
- タグ: 表の中の図,ヒートマップ,データバー

### S083 Primer（GitHub） relative-time（相対と日時の使い分け）

> Dates and times almost always appear relative to the current date, using short-hand formats to help users quickly determine how old something is or how soon something will be.
>
> For dates that are more than 1 month from the current date, it can be more useful to display the date-time, as these items are less "current" and more "historical".

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/relative-time/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/relative-time.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 相対時刻を基本にしつつ、1 か月を超えたら日付に切り替える。『現在に近いものは相対、古いものは歴史＝日付』という切り替え方の例。
- ライセンス: primer/design: MIT
- タグ: 時間,相対時刻

### S084 Primer（GitHub） relative-time（正確な日時にすべきもの）

> Some dates are especially sensitive and always should be displayed in a precise date-time format, such as the creation or expiration of certificates and keys. When a user needs to take action before a particular time (such as an expiry date) then the precise date time should be displayed.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/relative-time/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/relative-time.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 期限など『その時刻までに行動する』日時は、相対でなく正確な日時で示す。証明書・鍵の作成日と期限が例。
- ライセンス: primer/design: MIT
- タグ: 時間,期限

### S085 Primer（GitHub） relative-time（経過・残り）

> Some dates and times represent the start or (expected) end of an actively running task, for these the elapsed or remaining time should be displayed, as this information is more useful than when a task started.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/relative-time/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/relative-time.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 実行中の処理は『いつ始まったか』でなく『何分経ったか／あと何分か』を出す。
- ライセンス: primer/design: MIT
- タグ: 時間,経過,残り

### S086 Primer（GitHub） relative-time（短縮表記と精密な日時の出し方）

> We encourage to use long date formats (e.g. 2 months ago) instead of the micro format (e.g. 2mo) on mobile screens or narrow spaces, as it can be difficult for users to understand, it doesn't support browser translation, and causes issues with assistive technologies.
>
> This means that by default, the component is not accessible to keyboard users, as there is no browser-native mechanism to show title tooltips when navigating with a keyboard.
>
> Whenever the shorter relative time is presented to the user, there is a way for users to see the precise localized date/time as well. This method must work for all users – including keyboard and screen reader users.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/relative-time/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/relative-time.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「2mo」のような短縮は避ける。相対時刻の hover（title 属性）は keyboard 利用者に届かないので、詳細画面などに正確な日時を別途出す。
- ライセンス: primer/design: MIT
- タグ: 時間,相対時刻,アクセシビリティ

### S087 Primer（GitHub） timeline

> Timeline displays items on a connected vertical timeline. It's primarily used to document the history and activity of a given pull request or issue.
>
> The content within Timeline.Item should clearly communicate the status and state of that item

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/timeline/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/timeline.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 縦のタイムラインは、1 件の対象（PR・Issue）の履歴と活動を記録する部品。各項目の文面が状態を伝えること（装飾の区切りは支援技術に伝わらない）。
- ライセンス: primer/design: MIT。原稿冒頭に『Guidelines for this component are in progress』の注記あり
- タグ: 履歴,タイムライン

### S088 Ant Design data-format（絶対時刻と相対時刻）

> Absolute time is for users with high time accuracy requirements, it emphasizes the precise time point of information release.
>
> To the users, the accuracy of time is not so important as the immediacy of the information.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://ant.design/docs/spec/data-format/
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/615d1baef4a4d3197bd611651e6415d15d8bb4ca/docs/spec/data-format.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 絶対時刻は『正確さ』が要る利用者向け、相対時刻は『新しさ』が要る利用者向け。Cloudscape が『相対を既定』とするのに対し、Ant は相対を通知・メッセージに限る（S069）。どちらも製品の文脈の規則。
- ライセンス: ant-design: MIT
- タグ: 時間,相対時刻,絶対時刻

### S089 Cloudscape（AWS） patterns/general/timestamps（相対と絶対の使い分け）

> Users need to quickly see how long ago an event occurred, or how far in the future it will occur, and they don't need the specific datetime.
>
> Users need a specific date and time for when an event occurred or will occur.
>
> Relative timestamps are easier for users to read, so we recommend them for most use cases.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/general/timestamps/
- URL（原稿）: https://cloudscape.design/patterns/general/timestamps/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 相対は『どれくらい前か』、絶対は『いつか』を知りたいとき。既定は相対。S067 と同じ記述の別箇所。
- ライセンス: Cloudscape: components リポジトリのソースは Apache-2.0。cloudscape.design の文書本文には別の明示ライセンスが見つからず、フッターは (c) AWS・All rights reserved、利用条件は aws.amazon.com/terms。短い逐語引用に限る
- タグ: 時間,相対時刻,絶対時刻

### S090 Cloudscape（AWS） patterns/general/timestamps（ラベル・UTC・変更者）

> Timestamps should always be accompanied by a label that clearly and consistently describes what event the timestamp references.
>
> Always include the UTC offset, including for UTC itself.
>
> When it's important to identify who or what made a change, add the user or system's name after the timestamp and link to its profile.
>
> When reporting usage for billing, relative timestamps should use the same time unit as the resource is being billed at.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/general/timestamps/
- URL（原稿）: https://cloudscape.design/patterns/general/timestamps/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 時刻には『何の時刻か』のラベルを必ず付ける。UTC オフセットを常に書く。変更者は時刻の後ろに名前で足す。課金に関わる量は課金単位の時間で出す。
- ライセンス: Cloudscape: components リポジトリのソースは Apache-2.0。cloudscape.design の文書本文には別の明示ライセンスが見つからず、フッターは (c) AWS・All rights reserved、利用条件は aws.amazon.com/terms。短い逐語引用に限る
- タグ: 時間,ラベル,監査

### S091 UX Movement「Absolute vs. Relative Timestamps: When to Use Which」

> Use absolute timestamps when users can go back and make use of past content.
>
> Avoid confusing users by using a written date format on your timestamp.

- 媒体・日付: UX Movement 2015-05-19（サイト本人の記事）、取得 2026-11-16
- URL: https://uxmovement.com/content/absolute-vs-relative-timestamps-when-to-use-which/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 区分 A はサイト本人の記事の逐語照合。ただし個人ブログで調査の裏づけは無く、権威は弱い。『過去の内容を後から引く利用者には絶対時刻』『数字だけの日付は国で順序が違うので月名を書く』という実務の意見。PF の文面との一致に注意。
- タグ: 時間,絶対時刻

### S092 MDN time 要素

> It may include the datetime attribute to translate dates into machine-readable format, allowing for better search engine results or custom features such as reminders.

- 媒体・日付: MDN、取得 2026-11-16
- URL: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/time
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表示は相対でも、datetime 属性に機械可読の日時を持たせる実装の根拠（Cloudscape の time 要素の指示と対）。MDN の文章のライセンスは、取得したページの本文からは確認していない（未確認）。
- タグ: 時間,実装
