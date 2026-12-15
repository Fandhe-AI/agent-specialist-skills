# designer-creative-coding 出典台帳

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
| S01〜S22 | クリエイティブコーディングの系譜（Molnár・Fry・Reas・Maeda・p5.js・Chrome Experiments・three.js の起点） | [sources/s001-s022-lineage.md](sources/s001-s022-lineage.md) |
| S23〜S53 | Flash への批判・WebGL と WebGPU の標準化・three.js と MDN の仕様 | [sources/s023-s053-flash-webgl-standards.md](sources/s023-s053-flash-webgl-standards.md) |
| S54〜S72 | three.js・MDN・Khronos・web.dev による描画と性能の根拠 | [sources/s054-s072-rendering-performance.md](sources/s054-s072-rendering-performance.md) |
| S73〜S113 | 制作会社・個人の制作記録（abeto・Bruno Simon・Lusion・Awwwards） | [sources/s073-s113-studio-records.md](sources/s073-s113-studio-records.md) |
| S114〜S140 | 事例記事・動きの安全・代替表示（WCAG・WebKit・WHATWG・WebAIM） | [sources/s114-s140-cases-a11y-motion-safety.md](sources/s114-s140-cases-a11y-motion-safety.md) |
| S141〜S167 | シェーダーの学習・WebGL の周辺・追補（Quilez・Book of Shaders・メーリングリスト） | [sources/s141-s167-shaders-webgl-appendix.md](sources/s141-s167-shaders-webgl-appendix.md) |
| S168〜S201 | 進め方の出典（デザイン一般・制作会社の自己説明）と GLSL ES 1.00 の仕様 | [sources/s168-s201-process-and-shader-spec.md](sources/s168-s201-process-and-shader-spec.md) |
