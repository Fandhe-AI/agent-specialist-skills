# designer-brand 出典台帳

この台帳は、番号（S 番号。D 番号を持つ台帳は D 番号も）を変えずに、主題別のファイルへ分けた。番号で検索して、下の表から該当のファイルを開き、そのファイルの中で番号を検索する。通読しない。

## 凡例

検証区分（A・B・C・R・U など）の意味、照合の方法、帰属上の注意は [sources/legend.md](sources/legend.md) にある。引用の字形・文数の数え方もそこに書いた。

## 索引（論点から出典へ）

| 論点 | 出典（S 番号） |
|---|---|
| ロゴとは何か・識別・意味の源泉 | S01、S02、S03、S31 |
| ロゴ単体からアイデンティティシステムへ | S05、S06、S07、S08、S13、S14 |
| ガイドラインの構成・最小サイズ・余白・誤用の禁止 | S07、S14、S19、S20 |
| 日本（東京 1964・無印良品・佐藤可士和） | S09、S10、S11、S21、S22、S23 |
| 失敗・撤回・批判（Gap・London 2012・UC の請願・東京 2020） | S12、S17、S24、S25、S26、S27 |
| ブランドの没個性化・一貫性至上主義への批判 | S28、S29、S30、S04 |
| 法務の境界（商標調査） | S15、S16、S17、S32、S20 |
| 色のコントラスト比（文字と背景） | S33 |
| ロゴのライトとダークの版（`<picture>`・`light-dark()`・強制色モード・ロゴとコントラストの基準） | S42、S43、S44、S45、S46、S47 |
| 進め方（目的の言語化・理由と判断の区別・複数案・批評・既定の点検・参照の扱い） | S34、S35、S36、S37、S38、S39、S40、S41 |

## 出典の置き場（番号からファイルを引く）

| ファイル | 含む番号・節 | 主題（探すときに開く） |
|---|---|---|
| [legend.md](sources/legend.md) | 凡例・帰属上の注意 | 検証区分の意味・ライセンス欄と引用の数え方・帰属上の注意を確かめるとき |
| [logo-theory-identity.md](sources/logo-theory-identity.md) | S01〜S08 | Rand・ID 誌・IBM のロゴ・Vignelli・NASA Graphics Standards Manual（識別とアイデンティティの理論）を探すとき |
| [japan-guidelines-law.md](sources/japan-guidelines-law.md) | S09〜S21 | 無印良品・原研哉・佐藤可士和・Bierut・英国政府のアイデンティティ・USPTO の商標調査・東京 2020 の資料・CNCF と Python のブランド指針を探すとき |
| [failures-critique-olins.md](sources/failures-critique-olins.md) | S22〜S32 | 亀倉雄策・Gap のロゴ撤回・London 2012 のロゴ批判・没個性化（blanding）と一貫性至上主義への批判・Olins・J-PlatPat（商標検索）を探すとき |
| [contrast-process-dark-mode.md](sources/contrast-process-dark-mode.md) | S33〜S47 | 文字と背景のコントラスト比（WCAG）・Bierut と NN/g の進め方・AI の設計指針・Web デザインの均質化・MDN の picture・prefers-color-scheme・light-dark()・color-scheme・forced-colors を探すとき |
| [non-quote-refs.md](sources/non-quote-refs.md) | 節: 引用ではない参照（事実の根拠）、W3C の文書の権利表示 | 引用ではない事実の根拠・W3C のライセンス全文を探すとき |
| [unverified.md](sources/unverified.md) | 節: 未検証・伝聞、調査の限界 | 未検証・伝聞の一覧と、調査の限界を探すとき |

番号から引くときは「含む番号・節」の列で範囲を見つけ、そのファイルを `### S番号` で検索する。番号の範囲は項目の見出しから作った（欠番は含まない）。主題から探すときは「主題」の列で選ぶ。

## 未検証・伝聞

未検証の項目は番号を持たず、事実・引用として使わない。表と、調査の限界の節は [sources/unverified.md](sources/unverified.md) にある（この台帳の末尾にあたる）。
