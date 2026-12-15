# designer-ux-writing 出典台帳: 引用ではない参照（事実の根拠）（1）

`sources.md` から主題別に分けた出典台帳の一部（S216〜S228 の 13 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 引用ではない参照（事実の根拠）

### S216 Shopify Polaris（Content fundamentals）

- 要旨（逐語引用なし）: 声と調子を気にしすぎず「人間らしく聞こえる」ことに集中する。平易な語・短縮形（do not でなく don't）を使い、読解水準は米国の 7 学年程度を目安にする。声に出して読んで確かめる
- 媒体・日付: Polaris「Fundamentals」（commit 3f7954a）
- URL: https://github.com/Shopify/polaris-react-archive/blob/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/content/fundamentals.mdx
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/content/fundamentals.mdx
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 7 学年は目安で、根拠となる調査は示されていない。短縮形の推奨は GOV.UK（S006）と食い違う。ライセンス: Polaris の LICENSE は Shopify と連携するアプリへの利用に限るため、逐語引用せず要旨のみを置く

### S217 Atlassian Design System（Voice and tone）

- 要旨（逐語引用なし）: 声は Bold・Optimistic・Practical, with a wink の 3 特性。調子は利用者の状況（エラーか、成功か）で変える
- 媒体・日付: Atlassian Design System「Voice and tone」
- URL: https://atlassian.design/foundations/content/voice-tone
- 取得日: 2026-11-16
- 検証区分: R
- 備考: Atlassian Design System License は Add-on 開発のための限定許諾で、改変・翻訳・二次的著作物の作成を禁じる。逐語引用しない

### S218 （書誌）O'Reilly Japan『戦略的UXライティング ―言葉でユーザーと組織をゴールへ導く』

- 要旨（逐語引用なし）: O'Reilly Japan『戦略的UXライティング ―言葉でユーザーと組織をゴールへ導く』Torrey Podmajersky 著、中橋直也 監訳、松葉有香 訳、2022-04-26 発行、200 ページ、ISBN 978-4-87311-987-8、原書 Strategic Writing for UX。出版社の紹介文の要旨: UX テキストはタイトル・ボタン・説明文・音声の指示などを指し、3 つの架空の事例でボイスチャート（製品の原則・概念・語彙・冗長性・文法など）を作る。原書の出版年・ISBN は出版社ページを取得できず未照合
- 媒体・日付: 書誌（出版社・著者のページ）
- URL: https://www.oreilly.co.jp/books/9784873119878/
- 取得日: 2026-11-16
- 検証区分: A（書誌の照合のみ。本文は未照合）

### S219 Shopify Polaris（Error messages）

- 要旨（逐語引用なし）: 何が起きたかと次にすることを具体的に書く（数字・日付・利用者自身のデータ）。謝りすぎない。Shopify 側の原因でない限り「we」を持ち込まない。「invalid」のような専門用語を避ける。Do／Don't の例では、見出しを「Invalid bank account」でなく「入金できなかった」という事実と次の操作（口座情報の更新）にしている
- 媒体・日付: Polaris「Error messages」（照合に使った polaris-react-archive の commit 3f7954a、2026-09-09）
- URL: https://github.com/Shopify/polaris-react-archive/blob/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/content/error-messages.mdx（旧サイト polaris-react.shopify.com の該当頁は shopify.dev/docs/api/polaris の総合頁へ転送され、個別頁は残っていない）
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/content/error-messages.mdx
- 取得日: 2026-11-16
- 検証区分: R（要旨。原稿は取得済み・照合可能）
- 備考: Polaris の LICENSE は Shopify と連携するアプリへの利用に限る。リポジトリは archived（2026-09-11）、現行は shopify.dev/docs/api/polaris

### S220 Shopify Polaris（Empty state）

- 要旨（逐語引用なし）: 空の状態はページ全体が空のときの部品。機能の利点を説明し、主要な行動ボタンは 1 つにする。見出しは行動を促す形にする（「注文と請求書」でなく「注文を作って請求書を送る」型）。使っていないことで利用者に罪悪感を持たせない
- 媒体・日付: Polaris「Empty state」（commit 3f7954a）
- URL: https://github.com/Shopify/polaris-react-archive/blob/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/components/layout-and-structure/empty-state.mdx
- URL（原稿）: https://raw.githubusercontent.com/Shopify/polaris-react-archive/3f7954ae42fabf26d63cee68c23ceebfd7ef0972/polaris.shopify.com/content/components/layout-and-structure/empty-state.mdx
- 取得日: 2026-11-16
- 検証区分: R
- 備考: Carbon（S076）の「肯定文で」と方向は一致。ライセンス: Polaris の LICENSE は Shopify と連携するアプリへの利用に限るため、逐語引用せず要旨のみを置く

### S221 Atlassian Design System（Error messages）

- 要旨（逐語引用なし）: 「please」「sorry」を避ける。sorry はエラーを実際より深刻に見せ、please は権威と信頼を損ねうる、という理由づけ。題名は冠詞を除いて 3〜4 語を目安にし、題名だけで状況が分かるようにする
- 媒体・日付: Atlassian Design System「Error messages」
- URL: https://atlassian.design/foundations/content/designing-messages/error-messages
- 取得日: 2026-11-16
- 検証区分: R
- 備考: GOV.UK（S041・S042）は深刻な障害では sorry を使う。GitLab（S020）は迷惑をかけた場面の please を許す。3〜4 語は目安（根拠の調査なし）。ライセンス: Atlassian Design System License は改変・翻訳・二次的著作物の作成を禁じる限定許諾のため、逐語引用せず要旨のみを置く

### S222 Atlassian Design System（Success messages・Empty state）

- 要旨（逐語引用なし）: 成功メッセージの題名に、定型の成功を表す語を付けず、感嘆符も避ける（何にでも熱狂しない）。一方、空の状態の題名は、ふさわしければ「wink」（軽い遊び）を入れてよい場所とされる
- 媒体・日付: Atlassian Design System「Success messages」「Empty state」
- URL: https://atlassian.design/foundations/content/designing-messages/success-messages ・ https://atlassian.design/foundations/content/designing-messages/empty-state
- 取得日: 2026-11-16
- 検証区分: R
- 備考: ユーモアを「場所を限って許す」立場。GOV.UK（S005）・Google（S016）・Spectrum（S018）の「避ける」立場と対照。ライセンス: Atlassian Design System License は改変・翻訳・二次的著作物の作成を禁じる限定許諾のため、逐語引用せず要旨のみを置く

### S223 Atlassian Design System（Modal dialog・Flag）

- 要旨（逐語引用なし）: モーダルの主ボタンは題名を反映する（題名「Fork …」なら主ボタンは「Fork repository」）。フラグ（通知）のエラーでは非難を避け、こちらの不具合なら引き受ける。例として、主語を you にした「あなたの接続に問題がある」型ではなく、主語を we にした「こちらが接続に手間取っている」型を勧める（we を使って責任を引き受ける立場）
- 媒体・日付: Atlassian Design System「Modal dialog」「Flag」usage
- URL: https://atlassian.design/components/modal-dialog/usage ・ https://atlassian.design/components/flag/usage
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 主ボタンと題名の対応は Carbon（S073）・Apple（S051）と一致。we の使用は Apple（S009）・Fluent 2（S019）と食い違う。ライセンス: Atlassian Design System License は改変・翻訳・二次的著作物の作成を禁じる限定許諾のため、逐語引用せず要旨のみを置く

### S224 SmartHR Design System「アプリケーションのライティング」

- 要旨（逐語引用なし）: ボタンは押すと操作や処理が実行される部品なので、ラベルは利用者の操作を表す動詞の終止形で書く。画面の題名・項目名は名詞、ボタンは動詞という分担になる。
- 媒体・日付: SmartHR Design System（Web。ページの更新日は未確認）
- URL: https://smarthr.design/products/contents/ui-text/app-writing/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリ（kufu/smarthr-design-system）に LICENSE ファイルが無く、文書サイトの利用規約（https://smarthr.design/terms/）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）だけを置く。

### S225 SmartHR Design System「アプリケーションのライティング」

- 要旨（逐語引用なし）: 名詞に「する」が付いた動詞（追加する・削除する など）は「する」を省き、名詞の形でボタンに書く。短く簡潔になり、業務アプリケーションに合うから、と理由を述べる。目的語を付けるときは「の」でつながず、「を」でつなぐ。
- 媒体・日付: SmartHR Design System（Web。ページの更新日は未確認）
- URL: https://smarthr.design/products/contents/ui-text/app-writing/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリ（kufu/smarthr-design-system）に LICENSE ファイルが無く、文書サイトの利用規約（https://smarthr.design/terms/）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）だけを置く。省略の理由を「業務アプリケーション」という文脈に限って述べており、一般消費者向けにそのまま移せるとは書いていない。

### S226 SmartHR Design System「アプリケーションのライティング」

- 要旨（逐語引用なし）: リンク先を想像しにくい文言（「こちら」だけのリンクなど）を避け、できるだけ具体的に書く。文字数に制約がある場合の書き方（例外）も決めている。
- 媒体・日付: SmartHR Design System（Web。ページの更新日は未確認）
- URL: https://smarthr.design/products/contents/ui-text/app-writing/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリ（kufu/smarthr-design-system）に LICENSE ファイルが無く、文書サイトの利用規約（https://smarthr.design/terms/）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）だけを置く。参考文献に WCAG を挙げる。

### S227 SmartHR Design System「アプリケーションのライティング」（一覧）

- 要旨（逐語引用なし）: 監査ログに記録する操作の名前は名詞で終える形にし、説明文はです・ます調で動詞まで書く。文体を部品ごとに決めている。
- 媒体・日付: SmartHR Design System（Web。ページの更新日は未確認）
- URL: https://smarthr.design/products/contents/ui-text/app-writing/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリ（kufu/smarthr-design-system）に LICENSE ファイルが無く、文書サイトの利用規約（https://smarthr.design/terms/）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）だけを置く。文体を「部品ごと」に決める例。

### S228 SmartHR Design System「エラーメッセージ」

- 要旨（逐語引用なし）: エラーメッセージには、何が起きたか・なぜ起きたか・どうすればよいかの 3 要素を入れる。表示の優先順は、なぜ（原因）、どうすれば（対処）、何が（起きたこと）の順。
- 媒体・日付: SmartHR Design System（Web。ページの更新日は未確認）
- URL: https://smarthr.design/products/contents/error-messages/overview/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: リポジトリ（kufu/smarthr-design-system）に LICENSE ファイルが無く、文書サイトの利用規約（https://smarthr.design/terms/）は「提供コンテンツ」の再配布・他サイトへの掲載を NG とする。このため本文を転載せず、要旨（本 skill の言葉）だけを置く。結論（対処）を先にする公用文（S141）とは順序の考え方が異なるので、両方を示して選ばせる。
