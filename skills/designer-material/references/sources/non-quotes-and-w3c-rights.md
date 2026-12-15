# designer-material 出典台帳: 引用ではない参照と W3C の文書の権利表示

[sources.md](../sources.md) から分けた台帳の一部。引用ではない参照（N 番号）と、W3C の文書のライセンス全文を置く。

## 引用ではない参照（事実の根拠）

書籍など、Web に原文が無いものは逐語引用せず、書誌と要旨（本 skill の言葉）だけを記す。

| 参照 | 書誌 | 要旨と区分 |
|---|---|---|
| Alla Kholmatova『Design Systems』 | Smashing Media。紹介ページのメタ情報は 2017-10-10（S91）。出版年・ISBN は本文では未確認 | 出版社の紹介ページ（S91）は、本書をツールの話ではなく、チームが設計意図を一貫して形にするための共有言語のつくり方を扱う実践書と紹介し、デザイン原則の質を論じる章の無料 PDF 抜粋があるとする。それ以上の本文（機能パターンと知覚パターンの区別など、流通している要約）は未照合なので、本 skill では「書籍・未照合」として扱い、断定しない。区分 U（本文）／R（紹介文） |
| Brad Frost『Atomic Design』 | Brad Frost、2016 年。Web 版は https://atomicdesign.bradfrost.com/（無料）、電子書籍の販売あり | 5 段階の思考モデル、パターンライブラリの質、interface inventory、governance の問いは、Web 版の本文を取得して S48〜S51 に引いた。本の原型となった 2013 年頃のブログ記事（原子・分子の最初の提示）は取得しておらず、年は U |
| Nathan Curtis / EightShapes の記事群 | Medium（eightshapes-llc）。「Team Models for Scaling a Design System」2015-09-17 | 体制の 3 モデルは S60（B）と S61 で確認。他の記事（命名・トークン・バリアント・「Design systems 101」など）は未取得 |
| W3C Design Tokens Community Group の仕様 | Format・Color・Resolver の 3 モジュール、2025.10（2025-10-28）。https://www.designtokens.org/tr/2025.10/ | Format モジュールの本文を取得し S71。Color モジュールは 2026-11-16 に取得し S95。Resolver は目次の確認のみ。トークンは "$type"・"$value" を持つ JSON、エイリアスで他のトークンを参照、複合トークンあり、と仕様本文の例と用語節から確認した |
| Material Design 3 の公式ガイドライン | https://m3.material.io/（JS 描画） | 本文は未取得。GitHub の README が参照する先として、foundations/design-tokens/overview・styles/color・blog/science-of-color-design・blog/material-is-compose-first の存在は、README のリンクから確認した（リンク先の本文は未読） |
| Google I/O 2014 の Material Design の基調講演・セッション動画 | Android Developers のページ（S08）が「Introduction to Material Design」「Paper and Ink: The Materials that Matter」などの動画へリンクする | 動画の書き起こしは未取得。2014 年の発表の事実は、同ページと Gibson の回想（S09）にとどまる |

## W3C の文書の権利表示

本台帳が引用する W3C の文書の、URL・著作権表示・STATUS・ページがリンクするライセンスの記録である。2026-11-23 に各ページを取得して表記を写し、ページが指すライセンスの URL を開いて版を確かめた（各項目の取得日とは別）。本節は表記の記録であり、ライセンスの条件を満たすかの判断ではない。

| 番号 | 文書 | 著作権表示 | STATUS | ページがリンクするライセンス |
|---|---|---|---|---|
| S68 | [Design Tokens specification reaches first stable version \| Design Tokens Community Group](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply. | ページに表示なし | W3C Document License（2023 版） |
| S83 | [Understanding Success Criterion 1.4.3: Contrast (Minimum) \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S84 | [Understanding Success Criterion 1.4.11: Non-text Contrast \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S85 | [Understanding Success Criterion 2.5.8: Target Size (Minimum) \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |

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
