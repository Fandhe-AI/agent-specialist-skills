# designer-interaction 出典台帳: 引用ではない参照と W3C の文書の権利表示

[sources.md](../sources.md) から分けた台帳の一部。引用ではない参照（N01〜N09）と、W3C の文書のライセンス全文を置く。

## 引用ではない参照（事実の根拠）

書籍・有料論文など、Web に原文が無い、または取得できなかったもの。逐語の引用はしない。要旨は本 skill の言葉で、書誌情報は取得できた範囲だけ書く（取得できなかった項目は空欄でなく「未確認」と書く）。区分は「書籍・未照合」。

- N01 Dan Saffer, *Microinteractions*（刊行年は 2014 と NN/g が述べる。S119。出版社・ISBN・版は未確認）。トリガー・ルール・フィードバック・ループとモードの 4 部構成で語られることが多いが、取得できた本文（NN/g）はトリガーとフィードバックの組としか述べないので、4 部構成は書籍・未照合として、事実の主張に使わない。公式サイト microinteractions.com は、取得時に無関係なサイトへ転送された（ドメインの管理が変わった可能性）ため使っていない
- N02 Robert B. Miller, "Response time in man-computer conversational transactions"（1968。書誌は Nielsen の文（S04）と Laws of UX の参考一覧による。本文は未取得）と Card, Robertson, Mackinlay らの 1991 年の研究（Nielsen の文が [Card et al. 1991] と示す）。0.1・1・10 秒の出自。論文の本文は未照合
- N03 Walter J. Doherty and Arvind J. Thadhani, "The Economic Value of Rapid Response Time"（IBM、1982 年の報告）。取得できたのは Computer History Museum 所蔵の OCR 走査（S09・S10・S11）。IBM の旧ページ（vm.ibm.com/devpages/jelliott/）は取得時に図の画像のページしか残っておらず、本文は無かった。400 ms の記述は走査の本文に無い（Rupert が図を根拠に述べた値。図の出所は未確認。S12）。Laws of UX が述べる雑誌名（IBM Systems Journal）と共著者の綴り（Ahrvind）は、取得した IBM の走査と食い違う（走査は Arvind J. Thadhani）。書誌の確定は未了
- N04 Frank Thomas and Ollie Johnston, *Disney Animation: The Illusion of Life*（Chang & Ungar が参照する書籍。S133。刊行年・出版社は取得した本文で確認していない）。ディズニーの「12 原則」という数・名称は、この書籍の本文で確認していない。Lasseter（S130）は原則を個別の節で扱うが、取得した走査で数を確認していない。Lasseter の節には Squash and Stretch・Timing・Slow in and Slow out などの名がある
- N05 Walt Disney Studio の Bill Tytla の言葉（Lasseter の論文の巻頭の引用。1937-06-28 とされる）。孫引きで、一次は未確認。台帳の引用にしていない
- N06 Material Design の 2014 年の発表と旧 Material（m2.material.io）の motion の指針（Speed・Understanding motion）。m2・m3 のページは JavaScript で描くため本文を取得できず、Wayback の保存コピーも本文が空だった。Material の motion の数値は、Material Web のトークン（S27・S28・S29）だけが一次
- N07 Gitte Lindgaard らの研究（Web ページの第一印象は 50 ms で形成される）。NN/g の「Powers of 10」（https://www.nngroup.com/articles/powers-of-10-time-scales-in-ux/）が紹介するが、論文の本文は未取得。台帳の引用にしていない
- N08 Brad A. Myers, "The importance of percent-done progress indicators for computer-human interfaces"（1985）。Nielsen の文（S05 と同じ記事）と Laws of UX が参考として挙げるだけで、本文は未取得
- N09 Chrome・Safari・Firefox の View Transitions・scroll-driven animations の対応状況。取得した範囲では、同一文書の view transition が Chrome 111 から（S89）、`@starting-style` は MDN が 2024 年 8 月から全ブラウザー（S91）、Popover API は 2025 年 1 月から（S92）、`prefers-reduced-motion` は 2020 年 1 月から（S77）。scroll-driven animations と view transitions の MDN の Baseline の表示は、取得した本文から読み取れなかった。caniuse など対応表は取得していない。対応状況は時点情報で、使うときは実装の直前に確認する

## W3C の文書の権利表示

本台帳が引用する W3C の文書の、URL・著作権表示・STATUS・ページがリンクするライセンスの記録である。2026-11-23 に各ページを取得して表記を写し、ページが指すライセンスの URL を開いて版を確かめた（各項目の取得日とは別）。本節は表記の記録であり、ライセンスの条件を満たすかの判断ではない。

| 番号 | 文書 | 著作権表示 | STATUS | ページがリンクするライセンス |
|---|---|---|---|---|
| S85 | [CSS Transitions Module Level 1](https://www.w3.org/TR/css-transitions-1/) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive document license rules apply. | W3C Working Draft, 8 January 2026 | W3C Software and Document License（2023 版） |
| S94 | [Understanding Success Criterion 2.2.2: Pause, Stop, Hide \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S95、S96 | [Understanding Success Criterion 2.3.3: Animation from Interactions \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S97 | [Understanding Success Criterion 2.3.1: Three Flashes or Below Threshold \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S98 | [Understanding Success Criterion 2.1.1: Keyboard \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S99 | [Understanding Success Criterion 2.5.8: Target Size (Minimum) \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S100 | [Understanding Success Criterion 4.1.3: Status Messages \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S101 | [Developing a Keyboard Interface \| APG \| WAI \| W3C](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |
| S141 | [Media Queries Level 5](https://www.w3.org/TR/mediaqueries-5/) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive document license rules apply. | W3C Working Draft, 19 February 2026 | W3C Software and Document License（2023 版） |
| S142 | [CSS View Transitions Module Level 1](https://www.w3.org/TR/css-view-transitions-1/) | Copyright © 2024 World Wide Web Consortium. W3C® liability, trademark and permissive document license rules apply. | W3C Candidate Recommendation Draft, 28 March 2024 | W3C Software and Document License（2023 版） |
| S143 | [Scroll-driven Animations](https://www.w3.org/TR/scroll-animations-1/) | Copyright © 2023 World Wide Web Consortium. W3C® liability, trademark and permissive document license rules apply. | W3C Working Draft, 6 June 2023 | W3C Software and Document License（2015 版） |
| S167 | [Understanding Success Criterion 1.4.13: Content on Hover or Focus \| WAI \| W3C](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) | Copyright © 2026 World Wide Web Consortium. W3C® liability, trademark and permissive license rules apply unless otherwise noted. See Permission to Use WAI Material. | ページに表示なし | W3C Software and Document License（2023 版）※ |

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
