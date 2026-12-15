# designer-admin 出典台帳: 空・エラー・読み込み

`sources.md` から主題別に分けた出典台帳の一部（S093〜S107 の 15 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 空・エラー・読み込み

### S093 Cloudscape（AWS） components/table

> Use hyphen (-) for any empty values.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/components/table/
- URL（原稿）: https://cloudscape.design/components/table/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空値はハイフンで示す。Primer は逆に『空欄のまま・ハイフンや x を使わない』と述べる（食い違い）。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 表,空値

### S094 Cloudscape（AWS） patterns/general/empty-states

> An empty state occurs when users haven't created a resource or have deleted all existing resources. A zero results state occurs when users have filtered and there are no matches.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/patterns/general/empty-states/
- URL（原稿）: https://cloudscape.design/patterns/general/empty-states/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 『まだ無い』と『絞り込んで 0 件』を別の状態として扱う。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 空

### S095 Primer（GitHub） data-table.mdx

> Just don't use a character like “x” or “-”. It creates a weird experience for assistive technologies like screen readers.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://primer.style/product/components/data-table/
- URL（原稿）: https://raw.githubusercontent.com/primer/design/87f799f202ec95df15c99f473c9c0c803da8e6b3/content/components/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空セルは既定で空欄。必要なら不在を説明する文言を出す。記号（x や -）は使わない。Cloudscape（ハイフン）・antd（『-』『--』）と食い違う。
- ライセンス: primer/design: MIT
- タグ: 表,空値,食い違い

### S096 GitLab Pajamas table.md

> Null values should appear at the end of a sorted table in any sort direction.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/components/table
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/components/table.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 並べ替えで空値は昇順・降順どちらでも末尾。理由: 『空値を順序から切り離し、一般的なデータツールの利用者の期待に合う』（原文）。
- ライセンス: design.gitlab.com: MIT
- タグ: 表,並べ替え,空値

### S097 GitLab Pajamas empty-states.md

> Try to limit to 5 words (not counting articles or prepositions).

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://design.gitlab.com/patterns/empty-states
- URL（原稿）: https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com/-/raw/bff0fc3abf26d0781f647590df68597976cb82b3/contents/patterns/empty-states.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空の状態の見出しは 5 語程度まで・文末にピリオドを付けない。使用状況の分析（利用統計）を入れて改善する、という運用規則もある。
- ライセンス: design.gitlab.com: MIT
- タグ: 空,文言,数値

### S098 Ant Design data-format.en-US.md

> Display -- to express no-data status.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://ant.design/docs/spec/data-format/
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/615d1baef4a4d3197bd611651e6415d15d8bb4ca/docs/spec/data-format.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空値は『--』。data-display では『-』と書かれており、antd の中で表記が揺れている。
- ライセンス: ant-design: MIT
- タグ: 表,空値,食い違い

### S099 freee Vibes「コレクション画面」（空の状態 2 種）

> ユーザーが初めて機能を使う場合や、検索条件にマッチするオブジェクトが無い場合には 「検索条件に該当するオブジェクトが無いこと」を示したり、機能の説明をして使用を促したりするEmpty UIを用意してください。
> 一覧性を高めるために、フィルター部分の折り畳みを検討しても良いでしょう。

- 媒体・日付: freee/vibes examples/Collection.mdx、commit 94af08a397
- URL: https://github.com/freee/vibes/blob/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- URL（原稿）: https://raw.githubusercontent.com/freee/vibes/94af08a3974e22d7629baa7a0c856ad2d9270aa2/examples/Collection.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Apache License 2.0（リポジトリ直下の LICENSE.txt。2026-11-16 に確認）。引用可。
- 要旨: 初回で何も無い場合と検索結果が 0 件の場合の両方に空の画面を用意し、初回は機能の説明で使用を促す。詳細な絞り込み条件は一覧性のために折りたためる。SmartHR（S264）と同じく 2 種類の空を区別している。
- 使いどころ: 空の状態の 2 種。絞り込み条件の折りたたみ

### S100 ITmedia NEWS「使いにくい表・テーブル UI の改善点」（未設定と存在しない）

> 未設定は何も入力がない状態をそのまま示すとよいので空白のままでよいですが、存在しない項目は見る必要がないので「-」などの記号を入れるとよいでしょう。

- 媒体・日付: ITmedia NEWS（記者: 川村将人、ベイジの解説）、公開 2022-05-12・更新 2022-06-16
- URL: https://www.itmedia.co.jp/news/article/2205/12/1220512045/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 空欄には「未設定」と「そもそも存在しない」の 2 つの意味があり、前者は空白、後者は「-」と見分ける。SmartHR の空の項目の基準（S265）と一致する。
- 使いどころ: 空欄の見分け方（S265 と二重の根拠）

### S101 Kate Kaplan（Nielsen Norman Group）

> Inaccurate system-status messages for empty states are particularly harmful.

- 媒体・日付: NN/g「Designing Empty States in Complex Applications: 3 Guidelines」, 2021-09-19
- URL: https://www.nngroup.com/articles/empty-state-interface-design/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空の状態の文言が実際の状態と違うと害が大きい（読み込み中か 0 件かを混同させない）。

### S102 Jakob Nielsen

> 1.0 second is about the limit for the user's flow of thought to stay uninterrupted, even though the user will notice the delay. Normally, no special feedback is necessary during delays of more than 0.1 but less than 1.0 second, but the user does lose the feeling of operating directly on the data.

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-interaction S02。1 秒: 流れが途切れない限界。元の備考: 1 秒の限界。0.1 秒を超えると「データを直接操作している感覚」が失われる

### S103 Jakob Nielsen

> 10 seconds is about the limit for keeping the user's attention focused on the dialogue. For longer delays, users will want to perform other tasks while waiting for the computer to finish, so they should be given feedback indicating when the computer expects to be done.

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-interaction S03。10 秒: 終了見込みの表示が要る。元の備考: 10 秒の限界。これを超える待ちには終了見込みのフィードバックを出す

### S104 Vercel（Web Interface Guidelines）

> Minimum loading-state duration. If you show a spinner/skeleton, add a short show-delay (~150–300 ms) & a minimum visible time (~300–500 ms) to avoid flicker on fast responses.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-interaction S49。読み込み表示の出し始めの遅延と最短の表示時間（自社の目安）。元の備考: 読み込み表示の出し始めの遅延（約 150〜300 ms）と最短の表示時間（約 300〜500 ms）。「~」の付いた目安で、実験の値ではない

### S105 Vercel（Web Interface Guidelines）

> Stable skeletons. Skeletons mirror final content exactly to avoid layout shift.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-interaction S56。スケルトンは最終の形と同じにしてずれを避ける。元の備考: スケルトンは最終の内容と同じ形にして、レイアウトのずれを避ける

### S106 Samhita Tankala（NN/g）

> If a page takes less than 1 second to load, skeleton screens or spinners aren’t necessary, as they likely won’t make a difference to the users’ experience.

- 媒体・日付: Nielsen Norman Group「Skeleton Screens 101」2023-06-04（最終確認 2026-09-02）
- URL: https://www.nngroup.com/articles/skeleton-screens/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-interaction S106。1 秒未満ならスケルトンもスピナーも要らない。元の備考: 1 秒未満ならスケルトンもスピナーも不要。出すと画面が点滅して追いつけない感じになりうる（同記事）

### S107 Samhita Tankala（NN/g）

> Spinners or wait animations provide feedback to users that the system is working but don’t give any indication on how long users will have to wait; therefore, they are best used when the page takes 2–10 seconds to load. Similarly, skeleton screens should be used with a wait time that’s under 10 seconds. On the other hand, progress bars are strongly recommended for any page that takes longer that 10 seconds to load

- 媒体・日付: Nielsen Norman Group「Skeleton Screens 101」2023-06-04（最終確認 2026-09-02）
- URL: https://www.nngroup.com/articles/skeleton-screens/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 移し替え元: designer-interaction S107。スピナーは 2〜10 秒、進捗バーは 10 秒超。元の備考: スピナーは 2〜10 秒向け。スケルトンは 10 秒未満向け、進捗バーは 10 秒超（同記事）
