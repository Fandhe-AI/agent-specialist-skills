# designer-admin 出典台帳: 表と一覧（2）

`sources.md` から主題別に分けた出典台帳の一部（S019〜S033 の 15 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 表と一覧（続き）

### S019 Ant Design data-list.en-US.md

> Recommended by default. When used, when the content of the page is less than one page, the pager will not be displayed.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://ant.design/docs/spec/data-list/
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/615d1baef4a4d3197bd611651e6415d15d8bb4ca/docs/spec/data-list.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ページ送りを既定で推奨。1 ページに収まるならページャーを出さない（Cloudscape は『1 ページでもページ送りを表示する』と逆）。『同一ページ読み込み』は動態やメールなど『探すものが先頭付近にある』場合。
- ライセンス: ant-design: MIT
- タグ: 表,ページ送り,食い違い

### S020 デジタル庁デザインシステムβ版「テーブル／データテーブル（使い方）」（結合・リンク・行選択）

> データテーブルの場合は、セルの結合は原則として行いません。セルが結合されると、データの再利用が難しくなります。
> 行全体をリンクにすることはできません。
> セルのリンクが2つ以上の場合は、文字列ごとのリンクとします。セル全体をリンク領域にすることはできません。

- 媒体・日付: デジタル庁デザインシステムβ版 v2.18.2、ページ更新 2026-10-14
- URL: https://design.digital.go.jp/dads/components/table/usage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: デジタル庁デザインシステムの出典記載の規定（利用上の注意事項）に従い、出典を示して短く引用する。編集・加工はしない。
- 要旨: データテーブルではセルを結合しない（再利用しにくくなる）、行全体をリンクにしない、セル内にリンクが複数あるときは文字列ごとのリンクにする、という制約を置く。行クリックで遷移させる実装（freee の Vibes は行クリックを許す）とは立場が異なる。
- 使いどころ: 表の部品の制約。行リンクの扱いの違い（S119 と対比）

### S021 デジタル庁デザインシステムβ版「リソースリスト」

> 各項目の値を比較したり、複数の列で構成されるデータを分析したりする場合は、行と列を使ったテーブルのほうが適しています。
> アイテム全体をクリッカブルエリア（フォーカス可能エリア）にした場合は、中にリンクやボタンを置かない

- 媒体・日付: デジタル庁デザインシステムβ版 v2.18.2、ページ更新 2026-09-09
- URL: https://design.digital.go.jp/dads/components/resource-list/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: デジタル庁デザインシステムの出典記載の規定（利用上の注意事項）に従い、出典を示して短く引用する。編集・加工はしない。
- 要旨: 比較・分析にはテーブル、独立した項目を並べるならリソースリスト（カード風）と使い分ける。項目全体を押せる領域にした場合、その中に別のリンクやボタンを置かない（押し間違いと読み上げの混乱を避ける）。
- 使いどころ: 表かカードかの選択。カードを並べすぎる失敗への牽制

### S022 ITmedia NEWS「使いにくい表・テーブル UI の改善点」（NG 例: 件数・揃え）

> 合計件数は管理項目の最も重要な情報の一つなので、テーブルでは一番目立つ場所に表示する方がよいでしょう。
> B2B SaaSでは、文字量の多いデータをテーブルに表示することも多いことから、中央ぞろえだと文字量の差で大きく目線がぶれ、読み取りにくくなります。

- 媒体・日付: ITmedia NEWS（記者: 川村将人、ベイジの解説）、公開 2022-05-12・更新 2022-06-16
- URL: https://www.itmedia.co.jp/news/article/2205/12/1220512045/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 表の NG 例として、合計件数が左下の目立たない位置にあること、中央揃えで文字量の差により視線がぶれることを挙げる。
- 使いどころ: 件数の置き場所と中央揃えの問題

### S023 ITmedia NEWS「使いにくい表・テーブル UI の改善点」（OK 例: 数値と固定列）

> 複数のデータを比較して見ることが多い数値は、右ぞろえにしましょう。金額によく入る3桁カンマの位置もそろい、見やすくなります。
> 主要な列とは、その列を見れば何のデータか認識できる列のことです。
> しかし、あまり多くの項目を固定列にすると横スクロールできる範囲が狭くなるため、バランスが重要です。

- 媒体・日付: ITmedia NEWS（記者: 川村将人、ベイジの解説）、公開 2022-05-12・更新 2022-06-16
- URL: https://www.itmedia.co.jp/news/article/2205/12/1220512045/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 数値は右揃えにして 3 桁カンマの位置を揃える。主要な列（顧客名・社員名・履歴なら時刻）を左に固定する。ただし固定しすぎると動く範囲が狭くなる。デジタル庁（S138）は数値と日付を右寄せとする。
- 使いどころ: 数値の揃え・固定列の選び方。S138 と対比

### S024 ITmedia NEWS「使いにくい表・テーブル UI の改善点」（ソートを意識した列）

> 例えば契約期間は、契約開始日、契約終了日の2列に分けると、それぞれをソートでき、対象の顧客を探しやすくなります。

- 媒体・日付: ITmedia NEWS（記者: 川村将人、ベイジの解説）、公開 2022-05-12・更新 2022-06-16
- URL: https://www.itmedia.co.jp/news/article/2205/12/1220512045/2
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 業務データを探す軸になる値は、並べ替えできる単位で列を分ける。「契約期間」を 1 列に詰めず、開始日と終了日に分ければ終了間近の顧客を探せる。
- 使いどころ: 列の分け方。1 列に詰め込む失敗

### S025 Fixel（デザイン会社）インタラクション＆インフォメーションデザイナー「一覧画面の UX/UI デザイン。押さえるべきポイントとは？」

> それは、利用目的に合わせ「ユーザーがその時に必要とする、情報(データ)を素早く探し出せること」だと考えられます。
> そのために、何の情報があると行動できるか・判断ができるか
> データベースから取得できるデータかどうか

- 媒体・日付: note、2025-05-12
- URL: https://note.com/fixel_/n/n82614bb8fb91
- 取得日: 2026-11-16
- 検証区分: A
- 備考: note の記事。短い引用にとどめる。
- 要旨: 一覧画面の役割を「必要な情報を素早く探し出せること」と置き、要件整理の問いを並べる（何を達成したいか、判断に要る情報、件数の幅、探す仕組み、表示形式、並び順、表示領域、取得可能性、性能）。「データベースから取れるか」を問いに含める点が、画面と DB の関係を扱う実務的な指摘。
- 使いどころ: 一覧の要件整理の問い。判断に要る情報から列を決める

### S026 Qiita 投稿者（企業の技術部署の個人記事）「一覧表の列が増えすぎる？業務画面のテーブルを見やすく保つ設計メモ」

> 一覧画面の役割は、すべての情報を見せることではありません。
> 詳細情報は詳細画面に置く。一覧では判断に必要な情報に絞る。この分担が大事です。
> 「問い合わせでたまに使う」だけなら、一覧に常時出さず、詳細画面やコピー用メニューに逃がす選択もあります。

- 媒体・日付: Qiita、2026-07-27
- URL: https://qiita.com/girio-qiita/items/8ed944a0a9b6a93895c3
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Qiita の個人記事。デザイナーによる記事ではない点に注意。短い引用にとどめる。
- 要旨: 列を「識別する情報」「判断する情報」「詳細確認用の情報」の 3 種類に分け、最後は一覧に出さない。実装者個人の設計メモで、デザイナーの発言ではない。S253・S025 と同じ趣旨を、運用で列が増えていく過程の失敗談として書く。
- 使いどころ: 列が増え続ける失敗の記述（個人の経験談として）

### S027 Zenn 投稿者（個人）「業務画面のグリッド列設定をテーブルで管理する設計パターン」

> 一覧画面の UX は、1回の短縮時間よりも、利用頻度との掛け算で効きます。
> 同じ画面でも、現場担当、管理者、サポート担当では見たい列が違います。

- 媒体・日付: Zenn、2026-04-30
- URL: https://zenn.dev/tonbi_attack/articles/262912f345154c
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Zenn の個人記事。短い引用にとどめる。
- 要旨: 列幅と列順を利用者ごとにサーバー側へ保存する設計の記事。毎日使う一覧では「よく見る列を左に寄せる」小さな操作の繰り返しが効くという主張で、効果の数値例（10 秒 × 20 回）は筆者の例示であり計測値ではない。個人の実装メモで、デザイナーの発言ではない。
- 使いどころ: 保存したビュー・列設定の保存の根拠（経験則として）

### S028 Pencil & Paper（デザイン会社）

> It can become tricky, when using zebra stripes, to effectively differentiate between disabled, hover, focused and active states.

- 媒体・日付: Pencil & Paper「Data Table UX Patterns & Best Practices」（日付はページに明記なし）
- URL: https://www.pencilandpaper.io/articles/ux-pattern-analysis-enterprise-data-tables
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ゼブラは行の状態表現（無効・ホバー・選択）と衝突する、という否定側の根拠。NN/g（S045）は肯定側。

### S029 Pencil & Paper（デザイン会社）

> In the majority of cases, default sorting shows the most recent entries at the top (most recently created or modified) or entries most needing action (lowest inventory, most urgent priority).

- 媒体・日付: Pencil & Paper「Data Table UX Patterns & Best Practices」（日付はページに明記なし）
- URL: https://www.pencilandpaper.io/articles/ux-pattern-analysis-enterprise-data-tables
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 既定の並びは「新しい順」か「対応が要る順」。

### S030 Pencil & Paper（デザイン会社）

> Vertical separators can make the table become visually busy.

- 媒体・日付: Pencil & Paper「Data Table UX Patterns & Best Practices」（日付はページに明記なし）
- URL: https://www.pencilandpaper.io/articles/ux-pattern-analysis-enterprise-data-tables
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 縦罫は必須ではない。引くなら 1px 以下の薄い灰（同記事）。

### S031 Huijing Chen（Smashing Magazine）

> It would be useful to have some sort of indicator of which column is currently being sorted and in what order.

- 媒体・日付: Smashing Magazine「Table Design Patterns On The Web」, 2019-01-24
- URL: https://www.smashingmagazine.com/2019/01/table-design-patterns-web/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 並べ替えの列と向きを示す。実装寄りの記事。

### S032 Rain Noe（Core77）

> 'We have to be religiously consistent' to satisfy users who become attached to terminal's look and feel, says Bloomberg chief executive Lex Fenwick.

- 媒体・日付: Core77, 2013-05-16（Portfolio 誌の記事からの再引用。誌の日付は未確認）
- URL: https://core77.com/posts/24893/moneymaking-multi-monitor-mayhem-and-why-some-prefer-interface-design-that-sucks-24893
- 取得日: 2026-11-16
- 検証区分: B
- 備考: Core77 が Portfolio 誌の記事から引いた Fenwick の発言（Bloomberg 社内の発言の再引用）。Bloomberg 社のページは自動取得が拒否され、一次の照合はできていない。

### S033 UX Magazine（Core77 が引用したブロック引用）

> Simplifying the interface of the terminal would not be accepted by most users because, as ethnographic studies show, they take pride on manipulating Bloomberg's current "complex" interface.

- 媒体・日付: Core77, 2013-05-16（Portfolio 誌の記事からの再引用。誌の日付は未確認）
- URL: https://core77.com/posts/24893/moneymaking-multi-monitor-mayhem-and-why-some-prefer-interface-design-that-sucks-24893
- 取得日: 2026-11-16
- 検証区分: B
- 備考: Core77 が UX Magazine の記事「The Impossible Bloomberg Makeover」から引いたブロック引用（Core77 は「translated the spin」と紹介）。UX Magazine の原本は未取得（Wayback が 429）。民族誌の研究が根拠とされるが、本体は未確認。解釈であり事実として使わない。
