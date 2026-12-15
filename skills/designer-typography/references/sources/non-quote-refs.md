# designer-typography 出典台帳: 引用ではない参照と W3C の権利表示

`../sources.md` から分けたファイル。D01〜D04の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

## 引用ではない参照（事実の根拠）

逐語の引用を載せず、事実・書誌・時点情報の根拠として記録するもの。D 番号は引用の S 番号とは別。

### D01 ブラウザの対応状況（MDN browser-compat-data、2026-11-15 時点）

- 出典: mdn/browser-compat-data の main ブランチの JSON（`css/properties/text-spacing-trim.json`・`text-autospace.json`・`word-break.json`・`text-wrap.json`・`text-wrap-style.json`・`line-break.json`・`hanging-punctuation.json`）を 2026-11-15 に取得し、`version_added` を読んだ。区分 R（機械可読データ。引用ではない）。Edge・iOS 版 Safari・Android 版 Chrome は、データ上 Chrome・デスクトップ版 Safari の値を `mirror`（同じ）としている。数値は「その機能が最初に入ったバージョン」で、現在の利用者の割合ではない
- 対応状況は変わる。使う前に MDN・caniuse で再確認する（制作時の指針では日付つきで書く）

| 機能 | Chrome・Edge | Firefox | Safari | 備考 |
|---|---|---|---|---|
| `text-spacing-trim`（`normal`・`space-all`・`space-first`・`trim-start`） | 123 | 未対応 | 未対応 | データ上 `experimental: true`。`trim-both`・`trim-all` はデータに項目なし |
| `text-autospace`（`normal`・`no-autospace`・`ideograph-alpha`・`ideograph-numeric`） | 140 | 145 | 18.4 | `insert`・`replace` のキーワードは Safari 27 のみ。Chrome の `auto` などの一部は未対応 |
| `word-break: auto-phrase` | 119 | 未対応 | `preview`（Technology Preview） | 日本語のみ（Chrome の記事 S20）。言語は `lang` が前提 |
| `text-wrap: balance` | 114 | 121 | 17.5 | `text-wrap-style: balance` は Chrome 130・Firefox 124・Safari 17.5 |
| `text-wrap: pretty`（`text-wrap-style: pretty`） | 117（`text-wrap`）・130（`text-wrap-style`） | 未対応 | 26 | pretty の中身は UA 依存（S16） |
| `line-break`（`loose`・`normal`・`strict`・`auto`） | 25（値）・58（プロパティ） | 69 | 8（`loose`・`strict`）・11（プロパティ） | `anywhere` は Chrome 83・Firefox 69・Safari 13 |
| `hanging-punctuation` | 未対応 | 未対応 | `first`・`last`・`none`・`allow-end` は 10、`force-end` は 16.4 | プロパティ全体の行に `26.5` とあるが、値の行と食い違う。Safari 以外は未対応とのみ使う |

### D02 書籍・規格（本文を逐語引用しない）

- Robert Bringhurst『The Elements of Typographic Style』（Hartley & Marks）。欧文組版の定番書。逐語引用はしない。版・ISBN は未照合。Web 上の引用（行長 66 字など）は未検証の節に集める
- Josef Müller-Brockmann『Grid Systems in Graphic Design / Rastersysteme für die visuelle Gestaltung』（Niggli）。グリッドの主著。版年は資料により食い違う（neugraphic の注記は 1981 年の Niggli 版、別の資料は 1968 年の Niggli 版）。逐語引用は S39 の転載の抜粋に限る（B）
- Jan Tschichold『Die neue Typographie』（1928）。英訳版は UC Press 2006 年版（Ruari McLean 訳）。Penguin Books の組版規則（Penguin Composition Rules）は未取得
- Emil Ruder『Typographie』（Niggli）。逐語引用は S38 の Graphis 掲載文の転載（B）に限る
- Massimo Vignelli『The Vignelli Canon』（Lars Müller）。RIT Vignelli Center の無料 PDF から逐語引用（S32〜S36）。刊行年は取得テキストに無い
- 阿部卓也『杉浦康平と写植の時代 光学技術と日本語のデザイン』（慶應義塾大学出版会、2023）。マイナビ連載の参考文献欄に書名があることだけ確認した（逐語照合の対象は連載本文）。日本の写植とデザインの関係を扱う書籍として参照のみ
- JIS X 4051:2004「日本語文書の組版方法」（日本規格協会）。冊子 8,800 円（税込）、2023-10-20 に確認（有効）。S62。本文は取得せず、引用しない
- ISO 216（A 判）。規格本文は有料で未取得。S37 は Wikipedia 経由（B）

### D03 公式・業界の情報（引用の台帳以外の事実）

- デジタル庁デザインシステムの版は β 版 v2.18.2（取得日時点。ページの更新表示は 2026-08-05。S27・S28）。同ページの本文の行間の表は 100〜175%（用途別）、本文の最小サイズは 16 CSS px 以上。行長・段組の数値はこのページに無い
- 写研は 2026-10-14 に「Morisawa Fonts」で写研書体 35 書体の追加提供を開始（S59）。モリサワは 2021 年に写研との OpenType フォント共同開発に合意（S57）。2025 年に字游工房を吸収合併（S57 の沿革は 2025 年に字游工房の吸収合併を記載）。字游工房の公式ページは取得できなかった（調査の限界）
- Adobe と Google の Pan-CJK フォント（Source Han Sans／Noto Sans CJK）は 2014 年の発表（Adobe の記事は 2014-07-15。S63）。可変フォント版 Source Han Sans は 2021-04-08（S65）

### D04 `subgrid` の対応開始の版（MDN browser-compat-data、2026-11-16 時点）

- 出典: mdn/browser-compat-data の main ブランチの JSON（`css/properties/grid-template-columns.json`・`css/properties/grid-template-rows.json` の `subgrid` の項目）を 2026-11-16 に取得し、`version_added` を読んだ。区分 R（機械可読データ。引用ではない）。Edge は、データ上 Chrome の値を `mirror`（同じ）としている。数値は「その機能が最初に入ったバージョン」で、現在の利用者の割合ではない
- 対応状況は変わる。使う前に MDN・caniuse で再確認する（制作例では日付つきで書く）

| 機能 | Chrome・Edge | Firefox | Safari | 備考 |
|---|---|---|---|---|
| `grid-template-columns: subgrid` | 117 | 71 | 16 | 項目の status は `standard_track: true`・`experimental: false`（機能ごとのフラグで、ブラウザごとの値ではない） |
| `grid-template-rows: subgrid` | 117 | 71 | 16 | 同上。Edge は列・行とも `mirror` |

## W3C の文書の権利表示

本台帳が引用する W3C の文書の、URL・著作権表示・STATUS・ページがリンクするライセンスの記録である。2026-11-23 に各ページを取得して表記を写し、ページが指すライセンスの URL を開いて版を確かめた（各項目の取得日とは別）。本節は表記の記録であり、ライセンスの条件を満たすかの判断ではない。

| 番号 | 文書 | 著作権表示 | STATUS | ページがリンクするライセンス |
|---|---|---|---|---|
| S01、S02、S03、S04、S05、S06、S07、S08、S09、S10、S11 | [Requirements for Japanese Text Layout 日本語組版処理の要件（日本語版）](https://www.w3.org/TR/2020/NOTE-jlreq-20200811/) | Copyright © 2020 W3C® (MIT, ERCIM, Keio, Beihang). W3C liability, trademark and permissive document license rules apply. | W3C Working Group Note 11 August 2020 | W3C Software and Document License（2015 版） |
| S12、S13、S14、S15、S16 | [CSS Text Module Level 4](https://www.w3.org/TR/2026/WD-css-text-4-20260814/) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive document license rules apply. | W3C Working Draft, 14 August 2026 | W3C Software and Document License（2023 版） |
| S17 | [CSS Text Module Level 3](https://www.w3.org/TR/2026/CRD-css-text-3-20260814/) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive document license rules apply. | W3C Candidate Recommendation Draft, 14 August 2026 | W3C Software and Document License（2023 版） |
| S23、S25 | [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) | Copyright © 2020-2024 World Wide Web Consortium. W3C® liability, trademark and document use rules apply. | W3C Recommendation 12 December 2024 | W3C Document License（2023 版） |
| S24 | [Understanding Success Criterion 1.4.8: Visual Presentation \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S26 | [Understanding Success Criterion 1.4.4: Resize Text \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S67 | [Understanding Success Criterion 1.4.3: Contrast (Minimum) \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |

※ ページの末尾は左のライセンスにリンクするが、[Permission to Use WAI Material](https://www.w3.org/WAI/about/using-wai-material/) は WAI のページに Document License が適用されると書く。どちらが効くかは確かめていないので、両方の全文を下に置く。

### ライセンスの全文

#### W3C Software and Document License（2023 版）

https://www.w3.org/copyright/software-license-2023/

```text
By obtaining and/or copying this work, you (the licensee) agree that you have read, understood, and will comply with the following terms and conditions.

Permission to copy, modify, and distribute this work, with or without modification, for any purpose and without fee or royalty is hereby granted, provided that you include the following on ALL copies of the work or portions thereof, including modifications:

The full text of this NOTICE in a location viewable to users of the redistributed or derivative work.

Any pre-existing intellectual property disclaimers, notices, or terms and conditions. If none exist, the W3C software and document short notice should be included.

Notice of any changes or modifications, through a copyright statement on the new code or document such as "This software or document includes material copied from or derived from [title and URI of the W3C document]. Copyright © [$year-of-document] World Wide Web Consortium. https://www.w3.org/copyright/software-license-2023/"

Disclaimers

THIS WORK IS PROVIDED "AS IS," AND COPYRIGHT HOLDERS MAKE NO REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO, WARRANTIES OF MERCHANTABILITY OR FITNESS FOR ANY PARTICULAR PURPOSE OR THAT THE USE OF THE SOFTWARE OR DOCUMENT WILL NOT INFRINGE ANY THIRD PARTY PATENTS, COPYRIGHTS, TRADEMARKS OR OTHER RIGHTS.

COPYRIGHT HOLDERS WILL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF ANY USE OF THE SOFTWARE OR DOCUMENT.

The name and trademarks of copyright holders may NOT be used in advertising or publicity pertaining to the work without specific, written prior permission. Title to copyright in this work will at all times remain with copyright holders.
```

#### W3C Software and Document License（2015 版）

https://www.w3.org/copyright/software-license-2015/

```text
By obtaining and/or copying this work, you (the licensee) agree that you have read, understood, and will comply with the following terms and conditions.

Permission to copy, modify, and distribute this work, with or without modification, for any purpose and without fee or royalty is hereby granted, provided that you include the following on ALL copies of the work or portions thereof, including modifications:

The full text of this NOTICE in a location viewable to users of the redistributed or derivative work.

Any pre-existing intellectual property disclaimers, notices, or terms and conditions. If none exist, the W3C Software and Document Short Notice should be included.

Notice of any changes or modifications, through a copyright statement on the new code or document such as "This software or document includes material copied from or derived from [title and URI of the W3C document]. Copyright © [YEAR] W3C® (MIT, ERCIM, Keio, Beihang)."

Disclaimers

THIS WORK IS PROVIDED "AS IS," AND COPYRIGHT HOLDERS MAKE NO REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO, WARRANTIES OF MERCHANTABILITY OR FITNESS FOR ANY PARTICULAR PURPOSE OR THAT THE USE OF THE SOFTWARE OR DOCUMENT WILL NOT INFRINGE ANY THIRD PARTY PATENTS, COPYRIGHTS, TRADEMARKS OR OTHER RIGHTS.

COPYRIGHT HOLDERS WILL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF ANY USE OF THE SOFTWARE OR DOCUMENT.

The name and trademarks of copyright holders may NOT be used in advertising or publicity pertaining to the work without specific, written prior permission. Title to copyright in this work will at all times remain with copyright holders.
```

#### W3C Document License（2023 版）

https://www.w3.org/copyright/document-license-2023/

```text
By using and/or copying this document, or the W3C document from which this statement is linked, you (the licensee) agree that you have read, understood, and will comply with the following terms and conditions:

Permission to copy, and distribute the contents of this document, or the W3C document from which this statement is linked, in any medium for any purpose and without fee or royalty is hereby granted, provided that you include the following on ALL copies of the document, or portions thereof, that you use:

A link or URL to the original W3C document.

The pre-existing copyright notice of the original author, or if it doesn't exist, a notice (hypertext is preferred, but a textual representation is permitted) of the form: "Copyright © [$date-of-document] World Wide Web Consortium. https://www.w3.org/copyright/document-license-2023/"

If it exists, the STATUS of the W3C document.

When space permits, inclusion of the full text of this NOTICE should be provided. We request that authorship attribution be provided in any software, documents, or other items or products that you create pursuant to the implementation of the contents of this document, or any portion thereof.

No right to create modifications or derivatives of W3C documents is granted pursuant to this license, except as follows: To facilitate implementation of the technical specifications set forth in this document, anyone may prepare and distribute derivative works and portions of this document in software, in supporting materials accompanying software, and in documentation of software, PROVIDED that all such works include the notice below. HOWEVER, the publication of derivative works of this document for use as a technical specification is expressly prohibited.

In addition, "Code Components" —Web IDL in sections clearly marked as Web IDL; and W3C-defined markup (HTML, CSS, etc.) and computer programming language code clearly marked as code examples— are licensed under the W3C Software License.

The notice is:

"Copyright © 2023 W3C®. This software or document includes material copied from or derived from [title and URI of the W3C document]."

Disclaimers

THIS DOCUMENT IS PROVIDED "AS IS," AND COPYRIGHT HOLDERS MAKE NO REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, NON-INFRINGEMENT, OR TITLE; THAT THE CONTENTS OF THE DOCUMENT ARE SUITABLE FOR ANY PURPOSE; NOR THAT THE IMPLEMENTATION OF SUCH CONTENTS WILL NOT INFRINGE ANY THIRD PARTY PATENTS, COPYRIGHTS, TRADEMARKS OR OTHER RIGHTS.

COPYRIGHT HOLDERS WILL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF ANY USE OF THE DOCUMENT OR THE PERFORMANCE OR IMPLEMENTATION OF THE CONTENTS THEREOF.

The name and trademarks of copyright holders may NOT be used in advertising or publicity pertaining to this document or its contents without specific, written prior permission. Title to copyright in this document will at all times remain with copyright holders.
```
