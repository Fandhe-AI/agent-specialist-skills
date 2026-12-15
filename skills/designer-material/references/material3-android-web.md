# Material 3 の構造・Android・Web・Expressive の研究・制作時の指針

M3 の構造（テーマ・配色・型スケール・形・ダークテーマ・実装基盤の現況）・Android で作る・Web で使う・Expressive の研究の読み方・領域別の制作時の指針をまとめたファイル。M3 の値を述べる前、Android や Web の相談、Expressive の効果を述べる前、制作の案を出すときに開く。本文中の `references/`・`examples/` のパスは、この skill のディレクトリ（SKILL.md のある場所）からの相対で、節名の参照は [SKILL.md](../SKILL.md) か同じファイルの見出しを指す。

### Material 3 の構造（現行）

数値の出典は、Google の GitHub の文書（material-components-android）と Android Developers の文書で、2026-11-15 に取得した。公式サイトの文面（m3.material.io）は取得できていない。

- テーマ: color scheme・typography・shapes の 3 つ（S19）。
- 配色: 土台は 5 つのキーカラーで、各キーカラーは 13 トーンの tonal palette に対応する（S19）。アクセントは 3 群（Primary・Secondary・Tertiary）で、各群に 4〜5 の色の役割（color roles）がある（S18）。部品は色の値でなく、役割を参照する。
- 生成: かつては色を手で選んでいた（S17）。HCT（hue・chroma・tone）色空間（S17）。dynamic color は壁紙や選択色から配色を作り、Android 12 で追加された（S16）。壁紙を変えると全体の配色が変わる（S14）。
- 型スケール（baseline）: Display 57/45/36sp、Headline 32/28/24sp、Title 22/16/14sp、Body 16/14/12sp、Label 14/12/11sp（S21）。
- 形（角丸）: None 0、ExtraSmall 4、Small 8、Medium 12、Large 16、LargeIncreased 20、ExtraLarge 28、ExtraLargeIncreased 32、ExtraExtraLarge 48dp、Full 50%（S22）。
- elevation・motion・間隔: 現行値は未取得・未照合。初版の値（厚さ 1dp・FAB 静止 6dp 押下 12dp・8dp グリッド・画面端の余白 16dp など。S04・S05・S07）は歴史的な値で、現行の M3 の値として使わない。初版のモーションは線形を避ける原則だけを確認している（S06）。
- ダークテーマ: Compose では `isSystemInDarkTheme` で切り替える（S20）。M2 時代の推奨の表面色は #121212（S13）。M3 の baseline のダークの surface は neutral6 の指定（S18。表の見出しは Dark baseline。6 を tone と読むのは本 skill の読み）で、#121212 とは別である。
- 実装基盤: Web 版（Material Web Components）は 2024-06-10 の告知で保守モードに入った（S27）。README にも明記される（S26）。Views 版も保守モード（S28）。Android の UI は Compose First（S29）。

### Android で作る

- Compose First: Android の UI は Compose で作る、という立場を Android チームが 2026-05-19 の記事で示した（S29）。Views のコンポーネントは保守モードで、新機能は入らないが、廃止の予定もない（S29）。
- window size classes: 幅は compact < 600dp、medium 600dp 以上 840dp 未満、expanded 840dp 以上 1200dp 未満、large 1200dp 以上 1600dp 未満、extra-large 1600dp 以上。高さは compact < 480dp、medium 480dp 以上 900dp 未満、expanded 900dp 以上（S30）。画面の向きや端末の名前でなく、窓の大きさで切り替える（本 skill の整理）。
- canonical layouts: list-detail・supporting pane・feed の 3 つ（S33）。スマートフォンは一覧と詳細を別の画面に、広い窓では並べる、という使い分けが基本（本 skill の整理）。list-detail は窓の大きさに応じた切り替えで、業務画面の一覧・詳細の中身（列・状態・見出し）の設計ではない。後者は、導入されていれば designer-admin。
- タッチターゲット: 48dp × 48dp 以上を推奨。マウスやトラックパッドの入力では小さくてよい。Compose の Material 部品の多くは、この最小サイズを既定で確保する（S31）。
- 注意: Compose の部品名・API の細部は版で変わる。実装の前に Android Developers の最新の文書を確認する。

### Web で使う

- 選択肢（本 skill の整理。Material Web は保守モードで、新規採用の前に現況を確認する。S26・S27）: (a) Material Web を、保守モードを承知で使う。(b) Material の考え方（トークンの階層・color roles）を採り、部品は自社で作る。(c) 別の公開デザインシステムを土台にする（GOV.UK は S72、Carbon は S79、Polaris は S80、Fluent UI は S81）。
- トークンの命名は、システムトークンの色が `--md-sys-color-<token>` の形（S25）。自社のシステムで同じ形にする義務は無い。

### Material 3 Expressive の研究の読み方

Expressive の効果は Google 自身の報告で、独立の追試は見つけていない。原論文（CHI ’26）の本文・統計は未取得で、要旨とブログだけを取得した。「研究で証明された」ではなく「Google の研究が示唆した」と書く。次の数字は、条件が違うので混ぜない。

| 数字 | 出典 | 母集団・条件 | 最大か全体か |
|------|------|-------------|-------------|
| 46 件の研究・18,000 人超 | S35（ブログ） | 研究全体の規模 | 規模 |
| 主要な UI 要素を最大 4 倍速く見つけた | S36（ブログ） | M3 Expressive のデザイン。Send ボタンは図示された事例 | 最大値（up to） |
| 好みが最大 87% | S35（ブログ） | 18〜24 歳の層 | 最大・特定の層 |
| 注視 33% 速、課題完了 20% 速 | S39（CHI ’26 の要旨） | 48 人・10 アプリ。旧 Material との比較 | 要旨が述べる値（最大とは書かれていない） |

- 「最大 4 倍」（ブログ）と「33%」（要旨）は、どちらも視線の指標だが、同じ研究かは両者とも明記しておらず、直接比べられない（本 skill の注記）。
- 好みには穏やかな版を好む強い少数派がいた（S38）。結果は利用者の慣れの不足の影響も受けた（S38）。要旨自身が、柔軟性を増すことのリスクを指摘する（S39）。
- 批評家は、ボタンの見分けにくさを懸念した（S43、区分 C。実機での検証ではない）。
- 採るなら、主要な操作を目立たせる部分を取り、ラベルの削減や型を崩すレイアウトは避ける（本 skill の整理）。穏やかな選択肢を残す。銀行のような領域は別に考える（S37）。

### 制作時の指針

出典のある値は S 番号を付ける（`references/sources.md`）。「目安」は本 skill の目安（出典なし）で、公式の規定ではない。取得は 2026-11-15。

| 領域 | 指針 | 根拠 |
|------|------|------|
| 窓の大きさ | 幅 600・840・1200・1600dp、高さ 480・900dp が境界 | S30 |
| 操作対象 | Android は 48dp × 48dp 以上を推奨（ポインタ入力では小さくてよい）。Web の WCAG 2.2 は、ポインタ入力のターゲットを 24 × 24 CSS px 以上（例外の条件は未転記） | S31、S85 |
| 文字のコントラスト | 4.5:1 以上。大きい文字は 3:1 以上 | S83 |
| UI 部品・グラフィック | 隣接色に対して 3:1 以上（グラフィックは内容の理解に要る部分。ロゴは WCAG で例外。ロゴへの 3:1 は本 skill の目安） | S84 |
| 型スケール | M3 baseline の値は上の「Material 3 の構造」。日本語（CJK）の指針は未取得 | S21 |
| 形 | 角丸のスケールは上の「Material 3 の構造」。使う段数は目安 | S22 |
| 配色 | キーカラー 5・各 13 トーン。アクセント 3 群・各 4〜5 の役割 | S19、S18 |
| 間隔 | 初版は 8dp グリッド（歴史的な値）。現行は未取得。基本単位は目安 | S07 |
| elevation・motion | 初版の値は歴史的。現行は未取得。所要時間は目安 | S05、S06 |
| トークン | 3 階層。層の数・命名・個数は目安 | S23、S25 |
| 版 | MAJOR・MINOR・PATCH。互換性の基準はチームで決める | S82 |
| Trial の期間 | GOV.UK の運用の値は 6 か月。他へ転用しない | S75 |
