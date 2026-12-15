# designer-interaction 出典台帳

出典台帳の索引。台帳の本体は `sources/` の主題別ファイルに分けた（1 ファイルを 30KB 以内に収めるため）。S 番号・N 番号は振り直していない。番号から探すときは、下の表でファイルを引くか、`grep -n "^### S57 " sources/*.md` のように見出しを検索する。

## 節の所在

| 節 | ファイル |
|----|---------|
| 凡例・帰属上の注意（検証区分 A・B・C・R・U の意味・照合の方法・取得日・帰属の限定） | [sources/legend.md](sources/legend.md) |
| 引用の台帳（S 番号の項目） | 下の表 |
| 引用ではない参照（事実の根拠。N01〜N09）・W3C の文書の権利表示 | [sources/non-quotes-and-w3c-rights.md](sources/non-quotes-and-w3c-rights.md) |
| 未検証・伝聞・調査の限界 | [sources/unverified-and-limits.md](sources/unverified-and-limits.md) |

## 引用の台帳（S 番号とファイル）

| S 番号 | 主題 | ファイル |
|--------|------|---------|
| S01〜S29 | 応答時間・動きの長さ（Nielsen・IBM・web.dev・NN/g・Material Web のトークン） | [sources/s001-s029-response-time-duration.md](sources/s001-s029-response-time-duration.md) |
| S30〜S61 | 実務者の記事・実装指針（Emil Kowalski・Rauno Freiberg・Jakub Krehel・Vercel・Superhuman・Raycast） | [sources/s030-s061-practitioner-guidelines.md](sources/s030-s061-practitioner-guidelines.md) |
| S62〜S93 | Apple の HIG と Web 標準（MDN・WebKit・Chrome・W3C CSS） | [sources/s062-s093-apple-web-platform.md](sources/s062-s093-apple-web-platform.md) |
| S94〜S129 | 動きを減らす設定・アクセシビリティ・状態の見せ方・AI の応答 | [sources/s094-s129-accessibility-states-ai.md](sources/s094-s129-accessibility-states-ai.md) |
| S130〜S149 | 動きの原則・デザイン史・Web 標準の追補 | [sources/s130-s149-motion-principles-standards.md](sources/s130-s149-motion-principles-standards.md) |
| S150〜S168 | 作り方の進め方（方向性の決め方・絞り方・批評・引き渡し）と追補 | [sources/s150-s168-process.md](sources/s150-s168-process.md) |
