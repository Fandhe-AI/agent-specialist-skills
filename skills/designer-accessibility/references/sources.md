# designer-accessibility 出典台帳

`designer-accessibility`（アクセシビリティの専門家）の `SKILL.md`・`examples/`・`references/` が根拠にする出典の台帳。規格・法令・行政資料、実務・確かめ方・デザインシステム、歴史・批判・OSS と UI ライブラリの既定値、作り方の進め方の出典を、主題ごとに並べ、S001 から連番を振っている。引用原文・発言者や媒体・日付・URL・取得日・検証区分を記す。台帳は通読せず、番号で検索して該当の項目だけ読む。

全 256 件。逐語の引用を持つ項目が 251 件、逐語の引用を載せない要旨のみの項目（「引用ではない参照」）が 5 件。「引用ではない参照」は、同名の節にある。

## ファイルの索引

台帳は主題別に `sources/` の下へ分けた（元は 1 ファイル）。S 番号は振り直していない。主題から探すときは下の表で選び、該当のファイルだけを読む。番号から探すときは `references/` で `grep -rn "^### S123 " sources/` を実行する。

| 主題（元の節） | 番号 | ファイル |
|---|---|---|
| 凡例・帰属上の注意・主題別の件数 | 番号なし | [legend-and-attribution.md](sources/legend-and-attribution.md) |
| WCAG と達成基準（1） | S001〜S023 | [wcag-1.md](sources/wcag-1.md) |
| WCAG と達成基準（2） | S024〜S046 | [wcag-2.md](sources/wcag-2.md) |
| ARIA・APG・名前の算出・HTML と CSS | S047〜S077 | [aria-apg-html-css.md](sources/aria-apg-html-css.md) |
| 国内の制度と JIS（1） | S078〜S090 | [jp-law-jis-1.md](sources/jp-law-jis-1.md) |
| 国内の制度と JIS（2） | S091〜S103 | [jp-law-jis-2.md](sources/jp-law-jis-2.md) |
| 海外の制度と訴訟・支援技術での確かめ方 | S104〜S128 | [overseas-law-and-assistive-tech.md](sources/overseas-law-and-assistive-tech.md) |
| 自動検査とその限界 | S129〜S145 | [automated-testing.md](sources/automated-testing.md) |
| デザインシステムと画面の型ごとの指針 | S146〜S176 | [design-system-patterns.md](sources/design-system-patterns.md) |
| 認知・動き・色覚・低視力・障害のある利用者との評価 | S177〜S200 | [cognition-and-evaluation.md](sources/cognition-and-evaluation.md) |
| 歴史と障害の捉え方（ユニバーサルデザイン・インクルーシブデザイン） | S201〜S217 | [history-of-disability-and-ud.md](sources/history-of-disability-and-ud.md) |
| 批判・限界・オーバーレイ | S218〜S229 | [critique-and-overlays.md](sources/critique-and-overlays.md) |
| OSS・UI ライブラリの既定値・作り方の進め方 | S230〜S245 | [library-defaults-and-process.md](sources/library-defaults-and-process.md) |
| 引用ではない参照（要旨のみ）・APG の個別パターン・補足の参照 | S246〜S256 | [non-quoted-and-apg-patterns.md](sources/non-quoted-and-apg-patterns.md) |
| W3C の文書の権利表示（1） | 番号なし | [w3c-rights-table.md](sources/w3c-rights-table.md) |
| W3C の文書の権利表示（2） | 番号なし | [w3c-license-texts.md](sources/w3c-license-texts.md) |
| 未検証・伝聞・確認できなかったもの | 番号なし | [unverified-and-limits.md](sources/unverified-and-limits.md) |

## 探し方

- 検証区分（A・A-不在・B・C・R・U）の意味、帰属上の注意、全体の件数の内訳: [legend-and-attribution.md](sources/legend-and-attribution.md)
- 「媒体・日付」「URL」「取得日」「検証区分」は各項目の中にある。引用原文は項目ごとの引用ブロックにある
- 未検証・伝聞（SKILL.md では事実・引用として使わない）と、調査の限界・確認できなかったもの: [unverified-and-limits.md](sources/unverified-and-limits.md)
- 引用ではない参照・補足の参照など、元の節の名前で探すときは、表の「主題（元の節）」の欄から選ぶ
