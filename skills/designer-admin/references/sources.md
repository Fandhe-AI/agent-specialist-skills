# designer-admin 出典台帳

`designer-admin` の `SKILL.md`・`examples/`・`references/` が根拠にする出典の台帳。海外のデザインシステム・国内・実務と歴史・OSS とライブラリ・補充・国内の実務記事・作り方の進め方の各調査から使った出典を、主題ごとに並べて S001 から連番にした。引用原文・発言者や媒体・日付・URL・取得日・検証区分を記す。台帳は通読せず、番号で検索して該当の項目だけ読む。

全 320 件。逐語の引用を持つ項目が 287 件、「引用ではない参照」（逐語の引用を載せない要旨のみの項目と、不在確認の項目）が 33 件（S250 から始まる 32 件と、末尾の S320 の 1 件）。同じ URL で引用が重なった項目は 1 件にまとめた。

## ファイルの索引

台帳は主題別に `sources/` の下へ分けた（元は 1 ファイル）。S 番号は振り直していない。主題から探すときは下の表で選び、該当のファイルだけを読む。番号から探すときは `references/` で `grep -rn "^### S123 " sources/` を実行する。

| 主題（元の節） | 番号 | ファイル |
|---|---|---|
| 凡例・帰属上の注意・主題別の番号 | 番号なし | [legend-and-attribution.md](sources/legend-and-attribution.md) |
| 表と一覧（1） | S001〜S018 | [table-and-list-1.md](sources/table-and-list-1.md) |
| 表と一覧（2） | S019〜S033 | [table-and-list-2.md](sources/table-and-list-2.md) |
| 詳細画面 | S034〜S047 | [detail-screens.md](sources/detail-screens.md) |
| 状態・色 | S048〜S065 | [states-and-color.md](sources/states-and-color.md) |
| 表の中の図・比較・時間 | S066〜S092 | [in-table-visuals.md](sources/in-table-visuals.md) |
| 空・エラー・読み込み | S093〜S107 | [empty-error-loading.md](sources/empty-error-loading.md) |
| 絞り込み・一括操作 | S108〜S134 | [filters-bulk-actions.md](sources/filters-bulk-actions.md) |
| 密度・熟練者・文言・国内の表記 | S135〜S159 | [density-and-jp-wording.md](sources/density-and-jp-wording.md) |
| ダッシュボードと指標・歴史 | S160〜S193 | [dashboard-and-history.md](sources/dashboard-and-history.md) |
| OSS・ライブラリの既定値（1） | S194〜S221 | [library-defaults-1.md](sources/library-defaults-1.md) |
| OSS・ライブラリの既定値（2）・批判 | S222〜S249 | [library-defaults-2.md](sources/library-defaults-2.md) |
| 引用ではない参照（事実の根拠）（1） | S250〜S265 | [factual-references-1.md](sources/factual-references-1.md) |
| 引用ではない参照（事実の根拠）（2） | S266〜S281 | [factual-references-2.md](sources/factual-references-2.md) |
| 国内の実務記事・画面デザインの進め方（1） | S282〜S294 | [jp-practice-articles-1.md](sources/jp-practice-articles-1.md) |
| 国内の実務記事・画面デザインの進め方（2） | S295〜S307 | [jp-practice-articles-2.md](sources/jp-practice-articles-2.md) |
| 作り方の進め方・W3C の文書の権利表示 | S308〜S320 | [process-and-w3c-rights.md](sources/process-and-w3c-rights.md) |
| 未検証・伝聞・調査の限界 | 番号なし | [unverified-and-limits.md](sources/unverified-and-limits.md) |

## 探し方

- 検証区分（A・A-不在・B・C・R・U）の意味、帰属上の注意、全体の件数の内訳: [legend-and-attribution.md](sources/legend-and-attribution.md)
- 「媒体・日付」「URL」「取得日」「検証区分」は各項目の中にある。引用原文は項目ごとの引用ブロックにある
- 未検証・伝聞（SKILL.md では事実・引用として使わない）と、調査の限界・確認できなかったもの: [unverified-and-limits.md](sources/unverified-and-limits.md)
- 引用ではない参照・補足の参照など、元の節の名前で探すときは、表の「主題（元の節）」の欄から選ぶ
