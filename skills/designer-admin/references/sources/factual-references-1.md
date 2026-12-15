# designer-admin 出典台帳: 引用ではない参照（事実の根拠）（1）

`sources.md` から主題別に分けた出典台帳の一部（S250〜S265 の 16 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 引用ではない参照（事実の根拠）

### S250 Polaris（Shopify） components/tables/index-table.mdx

- 要旨（逐語引用なし）: 50 件超でページ送り（Polaris の目安）。GitLab は 20 件超（コンパクトなら 40 件超）、Primer は 1 ページ 20 行から始める、と食い違う。
- 媒体・日付: 文書サイト（アーカイブ経由）、取得 2026-11-16
- URL: https://web.archive.org/web/2026/https://polaris-react.shopify.com/components/tables/index-table
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/components/tables/index-table.mdx
- 取得日: 2026-11-16
- 検証区分: R（要旨のみ。原稿の内容を確認した上での日本語の整理）
- ライセンス: Shopify/polaris-react-archive の LICENSE は Shopify 製品に連携・非競合の用途に権利を限る独自条件。逐語の引用・転載・翻訳をせず、要旨と分析のみ（区分 R 扱い・照合語を載せない）
- タグ: 表,ページ送り,数値

### S251 Polaris（Shopify） components/tables/data-table.mdx

- 要旨（逐語引用なし）: 折り返すほうを勧める。先頭が同じ語の行見出しは切ると区別がつかない。Cloudscape は切り詰めが既定。
- 媒体・日付: 文書サイト（アーカイブ経由）、取得 2026-11-16
- URL: https://web.archive.org/web/2026/https://polaris-react.shopify.com/components/tables/data-table
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/components/tables/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: R（要旨のみ。原稿の内容を確認した上での日本語の整理）
- ライセンス: Shopify/polaris-react-archive の LICENSE は Shopify 製品に連携・非競合の用途に権利を限る独自条件。逐語の引用・転載・翻訳をせず、要旨と分析のみ（区分 R 扱い・照合語を載せない）
- タグ: 表,切り詰め,食い違い

### S252 Polaris（Shopify） components/tables/data-table.mdx

- 要旨（逐語引用なし）: 単位は列見出しに入れ、セルには繰り返さない（例: 見出し『Temperature °C』）。小数桁は行ごとにそろえる（Keep decimals consistent）。
- 媒体・日付: 文書サイト（アーカイブ経由）、取得 2026-11-16
- URL: https://web.archive.org/web/2026/https://polaris-react.shopify.com/components/tables/data-table
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/components/tables/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: R（要旨のみ。原稿の内容を確認した上での日本語の整理）
- ライセンス: Shopify/polaris-react-archive の LICENSE は Shopify 製品に連携・非競合の用途に権利を限る独自条件。逐語の引用・転載・翻訳をせず、要旨と分析のみ（区分 R 扱い・照合語を載せない）
- タグ: 表,数値,単位

### S253 SmartHR Design System「よくあるテーブル」（情報の出し方）

- 要旨（逐語引用なし）: 表はオブジェクトの全項目を出す場所ではない。利用者が行を識別・比較できる情報を選んで出す、と明記している。列数に上限は設けないが、増やすほど認知負荷が上がるので十分に検討せよとも書く。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 列の取捨選択の根拠。「全列を出さない」の公式な言い切り

### S254 SmartHR Design System「よくあるテーブル」（横スクロール）

- 要旨（逐語引用なし）: 横スクロールは一覧性を下げるので、まず表示項目を精査して横スクロールを出さない設計を基本とし、どうしても省けないときだけ許容する。許容する場合は主要な操作列を固定する、またはフルスクリーンレイアウトで幅を広げる、という順序を示す。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 列を足す前に削る順序。固定列は最後の手段という位置づけ

### S255 SmartHR Design System「よくあるテーブル」（情報の省略）

- 要旨（逐語引用なし）: セル内を複数行にしたくないときは三点リーダーで省略し、全文は Tooltip で見せる。省略したままにはしない。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 長い文字列の切り方

### S256 SmartHR Design System「よくあるテーブル」（表の操作と一時操作の分け方）

- 要旨（逐語引用なし）: 表の周りの操作を 2 種に分ける。データを追加・変更する操作は見出しの右（表の外）に、検索・絞り込み・ダウンロード・ページ送りのようにデータを変えない一時的な操作は表のパネルの上部に置く。件数は「1-50 / 5,000」の形で現在位置を示し、1 ページは 20 から 50 件が多い。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 表まわりの操作の置き場所の分類。件数表示

### S257 SmartHR Design System「よくあるテーブル」（モバイル）

- 要旨（逐語引用なし）: 幅の要る表は狭い画面に向かないので、モバイルでは「よくあるリスト」に置き換える。リストは 1 ページ 5 から 20 件、1 項目につきステータスと最大 2 行分の情報だけを出し、出し切れない情報は詳細ビューへ回す。表のボタン最大 3 つはリストでは最大 2 つになる。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 表を狭い画面へ縮める時の削り方（何を落とすか）

### S258 Polaris（Shopify） patterns/resource-details-layout/variants/default.mdx

- 要旨（逐語引用なし）: 詳細画面は 2 カラム（主 2/3・副 1/3）で、同種の内容を 1 枚のカードにまとめ、小さな作業ごとに集中できるようにする。
- 媒体・日付: 文書サイト（アーカイブ経由）、取得 2026-11-16
- URL: http://web.archive.org/web/20250217013638/https://polaris.shopify.com/patterns/resource-details-layout
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/patterns/resource-details-layout/variants/default.mdx
- 取得日: 2026-11-16
- 検証区分: R（要旨のみ。原稿の内容を確認した上での日本語の整理）
- ライセンス: Shopify/polaris-react-archive の LICENSE は Shopify 製品に連携・非競合の用途に権利を限る独自条件。逐語の引用・転載・翻訳をせず、要旨と分析のみ（区分 R 扱い・照合語を載せない）
- タグ: 詳細,数値

### S259 SmartHR Design System「基本機能の共通設定」（一覧ビューと詳細ビュー）

- 要旨（逐語引用なし）: 管理系の画面を「一覧ビュー・詳細ビュー・アクションビュー」に分け、詳細ビューは一覧の行名リンクから入る。詳細の見出しはオブジェクトの名前（インスタンス名）、見出しの右に画面全体への操作を置き、主要な操作以外はドロップダウンにまとめる。削除のような破壊的な操作は一覧ではなく詳細ビューに置く。OOUI（オブジェクト指向 UI）の「コレクション」と「シングル」の考え方に基づく。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/main-admin-core-features/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/main-admin-core-features/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 詳細画面の見出しに置くもの。破壊的操作の置き場所

### S260 SmartHR Design System「DefinitionList」（参照用の項目表示）

- 要旨（逐語引用なし）: 編集しない画面（確認画面・参照用の表示）で名前と値を並べるときは定義リストを使う。氏名とヨミガナのように関連のある項目は横に並べて関連を示す。値の無い項目の扱いは S265 に従う。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/components/definition-list/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/components/definition-list/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 詳細画面のキーと値の並べ方

### S261 SmartHR Design System「視覚的グルーピング」

- 要旨（逐語引用なし）: 余白・矩形・罫線で情報のまとまりを示すとき、グループの入れ子を深くしない（深いほど関係の把握が難しくなる）。同じ階層・性質の要素は同じ表現で囲み、画面ごとに表現を変えない。深くなりそうなら情報設計や画面構成のほうを見直す。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/visual-grouping/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/visual-grouping/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 詳細画面の節の分け方。カードの入れ子への牽制

### S262 SmartHR Design System「よくあるテーブル」（ステータス列）

- 要旨（逐語引用なし）: 状態の列見出しは「ステータス」とし、同じ表に状態が複数ありどうしても呼び分けるときだけ「〇〇状況」とする。「状況」「状態」だけの見出しは何の状態か曖昧なので避ける。依頼・提出・承認のように段階のある業務で、いまどの段階かを伝える目的で使う。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 状態名・見出しの文言。承認フローの段階表示

### S263 SmartHR Design System「StatusLabel」（状態ラベルの使い方）

- 要旨（逐語引用なし）: 状態ラベルは 1 オブジェクトに 1 つ（開始前・進行中・完了のような生涯の段階。絞り込みと並べ替えの基準になる状態にだけ使う）。日数や件数のように個体ごとに変わる値はラベルに埋めず、別の列に文字で出す。色だけで状態を伝えず、名前を付ける。強調ありは「次に進むために利用者の操作が要る」状態に限る。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/components/status-label/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/components/status-label/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 状態の色とラベルの設計。「ラベルを増やさない」根拠

### S264 SmartHR Design System「よくあるテーブル」（0 件の表示）

- 要旨（逐語引用なし）: データが 1 件も無い初期状態では表を出さず、パネル中央に「{オブジェクト名}はありません。」と追加を促すボタンを置き、並べ替えや一括更新など対象が無いと成立しない操作と一時操作エリアは隠す。検索や絞り込みの結果が 0 件のときは、表のヘッダーと一時操作エリアを残し、「該当する…はありません。別の条件を試してください。」と出す。「何も無い」と「絞り込みで 0 件」を別の状態として設計している。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/smarthr-table/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/smarthr-table/index.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 空・0 件の 2 種類の設計。文言の型

### S265 SmartHR Design System「値がない項目の表示」

- 要旨（逐語引用なし）: 値が無い項目は基本は空白。ただし入力できない項目（別の設定の結果、そもそも値を持てない項目）には「-」を無効色で出す。「未設定」と「存在しえない」を見分けさせる点は、ベイジの記事（S100）と同じ方針。
- 媒体・日付: SmartHR Design System（kufu/smarthr-design-system の main、commit 05a9425754、2026-11-16 時点）
- URL: https://smarthr.design/products/design-patterns/empty-data/
- URL（原稿）: https://raw.githubusercontent.com/kufu/smarthr-design-system/05a9425754795e79bba6c87dd144f077856f94cf/src/content/articles/products/design-patterns/empty-data.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリに LICENSE ファイルが無く、文書サイトの利用規約（terms.mdx）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）と短い照合語だけを置く。
- 使いどころ: 空欄の 2 つの意味の見分け方
