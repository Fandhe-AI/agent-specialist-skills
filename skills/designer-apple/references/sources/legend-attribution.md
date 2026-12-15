# designer-apple 出典台帳（凡例・帰属上の注意）

> `references/sources.md` から分けた。索引と S 番号の対応は [sources.md](../sources.md) にある。

## 凡例

- 検証区分
  - A: 原典・公式ページ・公式セッションのトランスクリプト・原典の保存コピー（Wayback Machine）・記者署名記事の本文を取得し、引用文が逐語で含まれることを機械的に照合した。口頭発言を媒体が文字にしたものは、その書き起こしの精度に依存する
  - B: 第三者の書き起こし、または他媒体経由の引用（原典との照合なし）。本人の発言である可能性は高いが、書き起こし・転載の誤りは排除できない
  - C: 批判・論評側の主張。引用が逐語であることのみを確認し、主張の因果は確認していない
  - R: 記者・第三者の地の文。発言者本人の発言ではない（本人発言として引用しない）
  - U: 未検証（末尾の一覧）。事実・引用として使わない
- 「本体掲載」は、`SKILL.md` 本体に英語原文のまま引用した項目。それ以外の項目は、本体では要旨（日本語）としてのみ使った根拠である
- 「使用箇所」（S51 以降）は、その出典の値・引用を使った `examples/`・`references/design-history.md`・`references/design-history-eras.md` のファイル、`SKILL.md` の箇所。ファイル内の S 番号の記載から機械的に集計した
- S51 から S78 の HIG の本文は、Apple が提供する各ページの本文データ（JSON 版）を取得して照合した。S79 以降の旧 HIG・発表資料は、Internet Archive の OCR 全文と Wayback Machine の保存コピーで照合した。WWDC の引用は公式トランスクリプトの本文との照合で、トランスクリプトの時刻は約 1 分単位の近似のため台帳には記載しない
- 数値（pt・px・比率・秒・スプリング値）は、区分 A で原文を確認できたものだけを「出典あり」として examples に使う。原文に無い値は、examples の中で「本 skill の目安（出典なし）」と明記している
- 引用文は英語原文を改変していない。原文のアポストロフィ・引用符・ダッシュの表記もそのまま残した
- 日本語の訳・要旨は本 skill の言葉であり、発言者本人の発言ではない
- 取得日は、出典ごとに最後に本文を確認した日。Wayback Machine の保存コピーを使った出典は、保存コピーの本文を照合した
- 体制・ガイドラインの記述は 2026-11-15 時点（Apple 公式 Leadership ページの取得日）

## 帰属上の注意

- 記者の地の文（区分 R）は Ive 本人の発言ではない。"thermal corner"（Mac Pro 2013）は Craig Federighi の発言で、Ive の発言ではない
- iPhone 発表（2007）と Design Matters（2025）は第三者の書き起こし経由。Design Matters は自動書き起こし由来の誤記を含みうる（同ページには年の誤記が疑われる箇所がある）
- Norman と Tognazzini の批判は主にソフト側（iOS 等）のインタラクション設計に向けたもの。Industrial Design の評価に流用しない
- Ive の 2024-2025 年の発言（Stripe・Rams Foundation 等）は退社後のもの。Apple 在籍期の哲学と混ぜない
- Steve Lemay の表記は Apple 公式 Leadership ページ（https://www.apple.com/leadership/、2026-11-15 取得）に合わせて "Steve Lemay, Vice President, Human Interface Design"。Molly Anderson は "Vice President, Industrial Design"（https://www.apple.com/leadership/molly-anderson/、同日取得）。Anderson の設計哲学を示す一次発言は Dezeen 2026-03-06 の 1 本のみで、断定の根拠にならない
- Dieter Rams の 10 原則は Vitsœ のページ（https://www.vitsoe.com/gb/about/good-design、2026-11-15 取得）が CC BY-NC-ND 4.0 のため、本 skill は原文の転載・翻訳をしない。`SKILL.md` は原則名の短い見出しと、Apple との対応関係の分析（本 skill の言葉）だけを載せる
- S79 以降（デザイン史）の英訳（Gropius・Tschichold・Müller-Brockmann・Ruder・Aicher など）は、原文（ドイツ語等）ではなく英訳の逐語で、原文との対応は確認していない。日本語にするときは英訳からの重訳と明記する
- デザイン史で、Apple の転換点の理由として挙げてよいのは、当時の Apple の文書・発表と、在籍中の役員が公の場で述べた発言に限る。Kare・Hertzfeld・Esslinger などの回想は当事者の回想で、Apple の見解ではない。回想の中の他人の台詞は引用しない
- Apple が公に述べた理由は、社内の実際の意思決定の理由と同じとは限らない。人事（Forstall の退任など）とデザイン方針の因果は、Apple が述べていないので断定しない
- 区分 R の機関の地の文（美術館・企業・大学のページ）は、年号の根拠に使い、本人の発言として引用しない。Cooper Hewitt のブログ記事（S100）は誤記が指摘されており、年号の根拠に使わない
