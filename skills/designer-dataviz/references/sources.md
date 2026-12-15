# designer-dataviz 出典台帳

出典台帳の索引。台帳の本体は `sources/` の主題別ファイルに分けた（1 ファイルを 30KB 以内に収めるため）。S 番号・N 番号は振り直していない。番号から探すときは、下の表でファイルを引くか、`grep -n "^### S57 " sources/*.md` のように見出しを検索する。

## 節の所在

| 節 | ファイル |
|----|---------|
| 凡例・帰属上の注意（検証区分 A・B・C・R・U の意味・照合の方法・取得日・帰属の限定） | [sources/legend.md](sources/legend.md) |
| 引用の台帳（S 番号の項目） | 下の表 |
| 引用ではない参照（事実の根拠。N01〜N23）・W3C の文書の権利表示 | [sources/non-quotes-and-w3c-rights.md](sources/non-quotes-and-w3c-rights.md) |
| 未検証・伝聞（事実・引用として使わない）・調査の限界 | [sources/unverified-and-limits.md](sources/unverified-and-limits.md) |

## 引用の台帳（S 番号とファイル）

| S 番号 | 主題 | ファイル |
|--------|------|---------|
| S01〜S22 | Tufte 本人の文章・Tufte の書籍ページと読者の投稿・Minard | [sources/s001-s022-tufte-minard.md](sources/s001-s022-tufte-minard.md) |
| S23〜S45 | Shneiderman・Heer・Munzner・Few・Kosara | [sources/s023-s045-frameworks-few-kosara.md](sources/s023-s045-frameworks-few-kosara.md) |
| S46〜S63 | 色と WCAG | [sources/s046-s063-color-wcag.md](sources/s046-s063-color-wcag.md) |
| S64〜S91 | 政府・組織・報道の実務指針 | [sources/s064-s091-government-media-practice.md](sources/s064-s091-government-media-practice.md) |
| S92〜S109 | Tufte への反論と軸の研究・折れ線・不確実性・統計 | [sources/s092-s109-rebuttal-axes-uncertainty-stats.md](sources/s092-s109-rebuttal-axes-uncertainty-stats.md) |
| S110〜S129 | 歴史と追補 | [sources/s110-s129-history-additions.md](sources/s110-s129-history-additions.md) |
| S130〜S138 | 2026-11-16 の追補（進め方の出典・ダーク配色・配色の切り替え・色の計算） | [sources/s130-s138-process-dark-theme-oklab.md](sources/s130-s138-process-dark-theme-oklab.md) |
