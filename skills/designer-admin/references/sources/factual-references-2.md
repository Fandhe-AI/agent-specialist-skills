# designer-admin 出典台帳: 引用ではない参照（事実の根拠）（2）

`sources.md` から主題別に分けた出典台帳の一部（S266〜S281 の 16 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 引用ではない参照（事実の根拠）（続き）

### S266 Polaris（Shopify） components/tables/index-table.mdx

- 要旨（逐語引用なし）: 490px 未満の画面では一括操作を隠してよいが、作業に不可欠でないときだけ。
- 媒体・日付: 文書サイト（アーカイブ経由）、取得 2026-11-16
- URL: https://web.archive.org/web/2026/https://polaris-react.shopify.com/components/tables/index-table
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/components/tables/index-table.mdx
- 取得日: 2026-11-16
- 検証区分: R（要旨のみ。原稿の内容を確認した上での日本語の整理）
- ライセンス: Shopify/polaris-react-archive の LICENSE は Shopify 製品に連携・非競合の用途に権利を限る独自条件。逐語の引用・転載・翻訳をせず、要旨と分析のみ（区分 R 扱い・照合語を載せない）
- タグ: 一括,狭い画面,数値

### S267 SmartHR Design System「よくあるテーブル」（行の操作と表の操作の数）

- 要旨（逐語引用なし）: 行ごとの操作ボタンは 1 行につき最大 3 つ、置く位置は視線導線に合わせて右端の列。表の外の操作エリア（追加・並べ替え・一括など）も最大 3 つで、超える分はドロップダウンメニューにまとめる。上限の 3 は出典あり（SmartHR の指針）で、他社にも当てはまる数値ではない。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 操作数の上限。数値は出典あり・ただし一社の方針と明記して使う

### S268 SmartHR Design System「表の一括操作」（選択状態の文言と件数）

- 要旨（逐語引用なし）: 一括操作エリアに、選択状態を日本語の文で出す（未選択・N 件選択・このページの全件・一覧の全件、の 4 型）。ページをまたぐ全件選択は別のリンクで明示し、一括操作ボタンは多くても 4 つ程度に抑える。「このページ」と「一覧全体」を言い分ける点が、日本の業務画面でよい手本になる。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/table-bulk-action/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/table-bulk-action/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 一括操作の選択状態の文言。ページ内全選択と全件選択の区別

### S269 SmartHR Design System「表の一括操作」（全選択チェックボックスの挙動）

- 要旨（逐語引用なし）: 全選択チェックボックスは、一部だけ選択された混在状態でクリックすると全解除になり、ページ送りをしたときも選択は維持せず全解除する。デジタル庁のデザインシステムは同じ混在状態のクリックで全選択になる（S116）ので、全選択の挙動は国内でも流派が割れている。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/table-bulk-action/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/table-bulk-action/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 誤操作を避ける選択解除の方針。S157 との対比

### S270 SmartHR Design System「フィルターのドロップダウン」

- 要旨（逐語引用なし）: 絞り込みはドロップダウンのパネルで足りるうちはそれで済ませ、条件が複雑で広さが要るときはダイアログにする（その場合は「フィルター」ボタンで呼ぶ）。モバイルではパネルをやめてダイアログにする。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/components/dropdown/filter-dropdown/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/components/dropdown/filter-dropdown/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 絞り込み UI の段階的な出し方

### S271 SmartHR Design System「SpreadsheetTable」（表計算ソフト風の表示）

- 要旨（逐語引用なし）: 取り込み前の CSV を確認する画面向けに、表計算ソフト風の表示部品を持つ。利用者が慣れた表計算の見た目を、取り込みの確認という特定の場面に限って使う、という位置づけ。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/components/spreadsheet-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/components/spreadsheet-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: Excel・CSV 文化との接点（一般の一覧には使わず、取り込み確認に限る）

### S272 Polaris（Shopify） design/layout/density.mdx

- 要旨（逐語引用なし）: 管理画面は『既定で高密度』で、作業に応じて段が変わる。高密度は一覧・表、低密度は商品詳細のような集中編集。Cloudscape の『既定はゆったり』と立場が異なる。
- 媒体・日付: 文書サイト（アーカイブ経由）、取得 2026-11-16
- URL: http://web.archive.org/web/20250214085946/https://polaris.shopify.com/design/layout/density
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/design/layout/density.mdx
- 取得日: 2026-11-16
- 検証区分: R（要旨のみ。原稿の内容を確認した上での日本語の整理）
- ライセンス: Shopify/polaris-react-archive の LICENSE は Shopify 製品に連携・非競合の用途に権利を限る独自条件。逐語の引用・転載・翻訳をせず、要旨と分析のみ（区分 R 扱い・照合語を載せない）
- タグ: 密度

### S273 SmartHR Design System「よくあるテーブル」（フルスクリーンレイアウト）

- 要旨（逐語引用なし）: 表を見る・操作すること自体が主たる業務の画面では、画面幅いっぱいのレイアウトを使う。その代わり 1 画面に表は 1 つだけで、縦スクロール時は見出し行を固定する。通常はパネル内の表で、ほかの要素や複数の表を同じ画面に置けるが、横幅は狭い。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 高密度・熟練者向けの画面の位置づけ（SmartHR は用途で 2 種に分けている）

### S274 SmartHR Design System「数え方・数字の表記」（数字・桁区切り・単位）

- 要旨（逐語引用なし）: 数字は半角の算用数字、3 桁ごとに半角カンマ。人は「名」、書類・依頼・申請・アカウントは「件」と数え分ける。ファイルサイズは数字と単位の間に空白を置かない。日本語の業務画面の表記の基準として、そのまま採用できる粒度の指針。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/contents/idiomatic-usage/count/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/contents/idiomatic-usage/count.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 数字・桁区切り・単位の表記

### S275 SmartHR Design System「日付・時刻・期間の表記」

- 要旨（逐語引用なし）: 画面の日付は表示言語に合わせた形式（日本語は 2025/01/01）、時刻は 24 時間制で hh:mm:ss（秒は省略可）、期間は「〜」でつなぐ。CSV や API のように機械が扱う日付は YYYY/MM/DD に固定。月日を 1 桁で書く、12 時間制にする、期間にハイフンを使うのは NG として挙げている。ヘルプなど説明文では「2025年1月1日」のような表記も許す。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/contents/idiomatic-usage/count/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/contents/idiomatic-usage/count.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 日付・時刻・期間の表記。和暦は S277

### S276 SmartHR Design System「CurrencyInput」（金額入力）

- 要旨（逐語引用なし）: 金額の入力欄は専用部品を使い、整数ならフォーカスを外した時点で 3 桁カンマに整形する。通貨記号や単位は入力欄の前後（prefix・suffix）に出し、「円」は後ろ、米ドルは前、という慣例に従う。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/components/input/currency-input/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/components/input/currency-input/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 金額の入力と単位の置き方

### S277 SmartHR Design System「WarekiPicker」（和暦入力）

- 要旨（逐語引用なし）: 紙の書類が和暦で書かれている業務向けに、和暦を貼り付けると西暦へ変換する入力部品を用意している。見た目からは和暦に対応していると分からないので、ラベルや説明文で明示する。和暦の扱いは「内部は西暦、入力の入り口で和暦を受ける」という形。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/components/wareki-picker/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/components/wareki-picker/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 和暦の扱い。帳票・紙の様式との接点

### S278 SmartHR Design System「アプリのライティング」（画面タイトル・ボタンの言葉）

- 要旨（逐語引用なし）: 画面タイトルと項目名は名詞（「権限の追加」）、ボタンは動詞の終止形（「権限を追加」）で、サ変動詞の「する」は省いて「追加」「削除」と短くする。業務アプリには短い文言が合うという理由づけがある。ダイアログの見出し「〇〇の追加」と実行ボタン「追加」は動作の語を一致させる。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/contents/ui-text/app-writing/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/contents/ui-text/app-writing.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 日本語の画面・ボタン・ダイアログの文言の型

### S279 SmartHR Design System「アプリのライティング」（一覧の見出しと戻るリンク）

- 要旨（逐語引用なし）: 一覧であることが明らかな表の見出し・一覧画面のタイトルには「一覧」を付けない（機能名とオブジェクト名が同じ場合だけ区別のため付ける）。一方で「戻る」リンクは戻り先を具体的に伝えるため「〇〇一覧に戻る」とする。移動は場所が分かれば「に」、相対的な位置なら「へ」。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/contents/ui-text/app-writing/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/contents/ui-text/app-writing.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 一覧の見出し・戻るリンクの文言

### S280 SmartHR Design System「アプリのライティング」（監査ログと複製名）

- 要旨（逐語引用なし）: 監査ログの操作内容は「ユーザーを作成」の体言止めで統一する。完結した文にすると表現が割れて検索性が落ち、文末の「〜しました」が一覧に並んでノイズになり横幅を食うため。読み手を管理者・情報システム担当者に限定し、読みやすさより一貫性・一覧性・検索性を取る、と優先順位を明示している。複製物の名前は末尾ではなく頭に「（コピー）」を付け、一覧での見分けやすさを保つ。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/contents/ui-text/app-writing/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/contents/ui-text/app-writing.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 履歴・監査ログの文言。一覧での視認性を理由にした命名

### S281 pro-components・Django admin・Tabler の不在確認

- 取得日: 2026-11-16
- 検証区分: A-不在（範囲限定）
- 備考: 『既定のままだと数字が右に揃わない・並べ替えの aria が無い』の根拠。範囲外（別パッケージ・テーマ・利用側の CSS）で足している可能性は残る。
- 内容: ProComponents の `src/table`・`src/field`・`src/descriptions` に `tabular-nums`・`aria-sort`・`align: 'right'` が 0 件。Django admin の `changelists.css` に右揃えの規則が 0 件で `admin_list.py` の行 class は `field-*`・`action-checkbox`・`nowrap` のみ。Tabler の `sortable.ts` に `aria-sort` が 0 件。
- 照合: grep の件数（0 件）。ProComponents は固定コミットの tarball（codeload）から src を展開して grep。
