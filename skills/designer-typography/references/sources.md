# designer-typography 出典台帳

この台帳は、番号（S 番号。D 番号を持つ台帳は D 番号も）を変えずに、主題別のファイルへ分けた。番号で検索して、下の表から該当のファイルを開き、そのファイルの中で番号を検索する。通読しない。

## 凡例

検証区分（A・B・C・R・U など）の意味、照合の方法、帰属上の注意は [sources/legend.md](sources/legend.md) にある。引用の字形・文数の数え方もそこに書いた。

## 出典の置き場（番号からファイルを引く）

| ファイル | 含む番号・節 | 主題（探すときに開く） |
|---|---|---|
| [legend.md](sources/legend.md) | 凡例・帰属上の注意 | 検証区分の意味・ライセンス欄と引用の数え方・帰属上の注意を確かめるとき |
| [jlreq.md](sources/jlreq.md) | S01〜S11 | W3C の日本語組版処理の要件（行頭・行末の禁則、約物、段組、縦組）を探すとき |
| [css-wcag-public-guidance.md](sources/css-wcag-public-guidance.md) | S12〜S29 | CSS Text・MDN・Chrome・Microsoft Learn の文字組の仕様、WCAG の文字サイズ・拡大、デジタル庁デザインシステムと文化庁の指針を探すとき |
| [western-typography.md](sources/western-typography.md) | S30〜S50 | Warde・Butterick・Vignelli・Ruder・Müller-Brockmann・Tschichold・Kinross・Licko・Carson・Tufte と ISO 216（A 判の比率）を探すとき |
| [readability-and-type-history.md](sources/readability-and-type-history.md) | S51〜S61 | Allsopp の Web デザインの考え方・可読性の研究（Legge と Bigelow・Arditi と Cho・Poole・Beier）・モリサワ・写研の沿革・写植機の歴史を探すとき |
| [standards-fonts-design-ai.md](sources/standards-fonts-design-ai.md) | S62〜S74 | JIS X 4051・Source Han Sans・Noto・行あたりの文字数の研究の紹介・コントラスト（WCAG 1.4.3）・AI の設計指針・Web デザインの均質化・NN/g・MDN の Subgrid と @supports を探すとき |
| [non-quote-refs.md](sources/non-quote-refs.md) | D01〜D04（節: 引用ではない参照（事実の根拠）、W3C の文書の権利表示） | ブラウザ対応状況（D01・D04）・書籍と規格（D02）・W3C のライセンス全文を探すとき |
| [unverified.md](sources/unverified.md) | 節: 未検証・伝聞（SKILL.md では事実・引用として使わない）、調査の限界 | 未検証・伝聞の一覧と、調査の限界を探すとき |

番号から引くときは「含む番号・節」の列で範囲を見つけ、そのファイルを `### S番号` で検索する。番号の範囲は項目の見出しから作った（欠番は含まない）。主題から探すときは「主題」の列で選ぶ。

## 未検証・伝聞（SKILL.md では事実・引用として使わない）

未検証の項目は番号を持たず、事実・引用として使わない。表と、調査の限界の節は [sources/unverified.md](sources/unverified.md) にある（この台帳の末尾にあたる）。
