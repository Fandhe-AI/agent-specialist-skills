# designer-accessibility 出典台帳: WCAG と達成基準（1）

`sources.md` から主題別に分けた出典台帳の一部（S001〜S023 の 23 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## WCAG と達成基準

### S001 W3C WCAG 2.2（序論・背景）

> Although these guidelines cover a wide range of issues, they are not able to address the needs of people with all types, degrees, and combinations of disability.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05） ／ Web Content Accessibility Guidelines (WCAG) 2.2（W3C 勧告。取得版の冒頭日付は 2024-12-12）（Abstract 付近）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 序論（非規範）。WCAG に適合しても、すべての障害の種類・程度・組み合わせの必要は満たせないと規格自身が述べる。「適合＝使える」と言い切らない根拠。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用 ／ 標準自身が限界を書いている箇所。「WCAG 適合 = 誰でも使える」という誤解への反証。

### S002 W3C WCAG 2.2（序論・2.2 で扱った領域）

> The Working Group considers that WCAG 2.2 incrementally advances web content accessibility guidance for all these areas, but underscores that not all user needs are met by these guidelines.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 認知・学習の障害、弱視、モバイル等の領域で前進したが、すべての必要は満たさないと作業部会が強調する。限界・批判の一次的な根拠（自己言及）。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S003 W3C WCAG 2.2（序論・4.1.1 の削除）

> WCAG 2.2 has removed one success criterion, 4.1.1 Parsing. Authors that are required by policy to conform with WCAG 2.0 or 2.1 will be able to update content to WCAG 2.2, but may need to continue to test and report 4.1.1.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05） ／ Web Content Accessibility Guidelines (WCAG) 2.2（W3C 勧告。取得版の冒頭日付は 2024-12-12）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 4.1.1 は 2.2 で削除。ただし制度が 2.0/2.1（JIS X 8341-3:2016 も 2.0 と一致）を参照する場合、4.1.1 の試験・報告が残りうる。国内の適合表明で注意。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用 ／ 削除理由として同文書の注記に「Assistive technology no longer has any need to directly parse」とある。支援技術の変化で基準が要らなくなった例。

### S004 W3C WCAG 2.2（4.1.1 Parsing の注記）

> This criterion was originally adopted to address problems that assistive technology had directly parsing HTML. Assistive technology no longer has any need to directly parse HTML. Consequently, these problems either no longer exist or are addressed by other criteria. This criterion no longer has utility and is removed.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 削除理由の規範文書内の記述。支援技術が HTML を直接解析しなくなったため。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S005 W3C WCAG 2.2（規範と参考の区別）

> The main content of WCAG 2.2 is normative and defines requirements that impact conformance claims.
>
> Non-normative material provides advisory information to help interpret the guidelines but does not create requirements that impact a conformance claim.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 注記・例・図は参考（非規範）。達成基準の本文と注記を混同しない。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S006 W3C WCAG 2.2（5.2.1 適合レベル）

> For Level AA conformance, the web page satisfies all the Level A and Level AA success criteria, or a Level AA conforming alternate version is provided.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: AA 適合の定義。適合はウェブページ単位（5.2.2 Full pages）。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S007 W3C WCAG 2.2（5.2.1 の注 2・AAA）

> It is not recommended that Level AAA conformance be required as a general policy for entire sites because it is not possible to satisfy all Level AAA success criteria for some content.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: サイト全体に AAA を一律に課すことは推奨されない。AAA の個別基準を目標に採るのは可。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S008 W3C WCAG 2.2（1.1.1 Non-text Content, Level A）

> All non-text content that is presented to the user has a text alternative that serves the equivalent purpose, except for the situations listed below.
>
> Success Criterion 1.2.2 Captions (Prerecorded)
>
> Captions (Prerecorded) (Level A) Captions are provided for all prerecorded audio content in synchronized media
>
> Success Criterion 1.2.3 Audio Description or Media Alternative (Prerecorded)
>
> Audio Description or Media Alternative (Prerecorded) (Level A) An alternative for time-based media or audio description of the prerecorded video content is provided for synchronized media
>
> Success Criterion 1.2.4 Captions (Live)
>
> Captions (Live) (Level AA) Captions are provided for all live audio content in synchronized media
>
> Success Criterion 1.2.5 Audio Description (Prerecorded)
>
> Audio Description (Prerecorded) (Level AA) Audio description is provided for all prerecorded video content in synchronized media

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 代替テキストは「同等の目的」を果たすこと。例外（装飾・テスト・CAPTCHA 等）は本文の列挙による。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S009 W3C WCAG 2.2（1.3.1 Info and Relationships, Level A）

> Information, structure, and relationships conveyed through presentation can be programmatically determined or are available in text.
>
> Success Criterion 1.3.2 Meaningful Sequence
>
> Meaningful Sequence (Level A) When the sequence in which content is presented affects its meaning, a correct reading sequence can be programmatically determined

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見た目で示す構造（見出し・表・ラベルの関係）をマークアップでも示す。デザインの引き継ぎで構造を指定する根拠。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S010 W3C WCAG 2.2（1.4.1 Use of Color, Level A）

> Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 色だけで状態・エラー・リンクを区別しない。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S011 W3C WCAG 2.2（1.4.3 Contrast (Minimum), Level AA）

> The visual presentation of text and images of text has a contrast ratio of at least 4.5:1, except for the following:
>
> Large-scale text and images of large-scale text have a contrast ratio of at least 3:1;

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 本文 4.5:1、大きな文字 3:1。例外（非活性の部品・装飾・ロゴ）は本文の列挙による。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S012 W3C WCAG 2.2（用語集 large scale (text)）

> with at least 18 point or 14 point bold or font size that would yield equivalent size for Chinese, Japanese and Korean (CJK) fonts

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 大きな文字の定義は pt（18pt・太字 14pt）で、CJK は「同等の大きさ」とだけ書く。和文の具体値は規格にない（px 換算・和文の値は目安扱い）。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S013 W3C WCAG 2.2（用語集 contrast ratio）

> (L1 + 0.05) / (L2 + 0.05), where L1 is the relative luminance of the lighter of the colors, and L2 is the relative luminance of the darker of the colors.
>
> Contrast ratios can range from 1 to 21 (commonly written 1:1 to 21:1).
>
> `L = 0.2126 * R + 0.7152 * G + 0.0722 * B where R , G and B are defined as:`
>
> if RsRGB <= 0.04045 then R = RsRGB/12.92 else R = ((RsRGB+0.055)/1.055) ^ 2.4
>
> RsRGB = R8bit/255

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: コントラスト比の式。計算は相対輝度（用語集 relative luminance）による。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S014 W3C WCAG 2.2（1.4.4 Resize Text, Level AA）

> Except for captions and images of text, text can be resized without assistive technology up to 200 percent without loss of content or functionality.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 200%。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S015 W3C WCAG 2.2（1.4.10 Reflow, Level AA）

> Vertical scrolling content at a width equivalent to 320 CSS pixels;
>
> 320 CSS pixels is equivalent to a starting viewport width of 1280 CSS pixels wide at 400% zoom.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 幅 320 CSS px で二方向スクロールなし（1280px の 400% 相当）。2 次元の配置が必要な部分（地図・データ表など）は例外。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S016 W3C WCAG 2.2（1.4.11 Non-text Contrast, Level AA）

> The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s):
>
> Visual information required to identify user interface components and states, except for inactive components or where the appearance of the component is determined by the user agent and not modified by the author;

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 部品の境界・状態・図の必要部分は隣接色と 3:1。入力欄の枠・チェック状態・グラフの線に効く。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S017 W3C WCAG 2.2（1.4.12 Text Spacing, Level AA）

> Line height (line spacing) to at least 1.5 times the font size;
>
> Spacing following paragraphs to at least 2 times the font size;
>
> Letter spacing (tracking) to at least 0.12 times the font size;
>
> Word spacing to at least 0.16 times the font size.
>
> Human languages and scripts that do not make use of one or more of these text style properties in written text can conform using only the properties that exist for that combination of language and script.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 利用者がこの値まで広げても内容・機能が失われないこと（作り手がこの値で組む義務ではない）。数値は出典あり。和文で単語間隔が無い場合の扱いは例外文による。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S018 W3C WCAG 2.2（2.1.1 Keyboard, Level A）

> All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes, except where the underlying function requires input that depends on the path of the user's movement and not just the endpoints.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 全機能をキーボードで。例外は手書きのような軌跡に依存する機能。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S019 W3C WCAG 2.2（2.2.2 Pause, Stop, Hide, Level A）

> For any moving, blinking or scrolling information that (1) starts automatically, (2) lasts more than five seconds, and (3) is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it unless the movement, blinking, or scrolling is part of an activity where it is essential;

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 自動で始まり 5 秒を超えて動くもの。カルーセル・自動再生の背景動画に効く。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S020 W3C WCAG 2.2（2.3.1 Three Flashes or Below Threshold, Level A）

> Web pages do not contain anything that flashes more than three times in any one second period, or the flash is below the general flash and red flash thresholds.
>
> Success Criterion 2.3.3 Animation from Interactions
>
> Animation from Interactions (Level AAA) Motion animation triggered by interaction can be disabled

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 1 秒に 3 回。閾値の定義は用語集。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S021 W3C WCAG 2.2（2.4.7 Focus Visible, Level AA）

> Any keyboard operable user interface has a mode of operation where the keyboard focus indicator is visible.
>
> Success Criterion 2.4.1 Bypass Blocks
>
> Bypass Blocks (Level A) A mechanism is available to bypass blocks of content that are repeated on multiple web pages
>
> Success Criterion 2.4.2 Page Titled
>
> Page Titled (Level A) Web pages have titles that describe topic or purpose.
>
> Success Criterion 2.4.3 Focus Order
>
> Focus Order (Level A) If a web page can be navigated sequentially and the navigation sequences affect meaning or operation, focusable components receive focus in an order that preserves meaning and operability.
>
> Success Criterion 2.4.4 Link Purpose (In Context)
>
> Link Purpose (In Context) (Level A) The purpose of each link can be determined from the link text alone or from the link text together with its programmatically determined link context
>
> Success Criterion 2.4.6 Headings and Labels
>
> Headings and Labels (Level AA) Headings and labels describe topic or purpose.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 焦点の表示を消さない。見え方の大きさ・コントラストは 2.4.13（AAA）が扱う。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S022 W3C WCAG 2.2（2.4.11 Focus Not Obscured (Minimum), Level AA, 2.2 で追加）

> When a user interface component receives keyboard focus, the component is not entirely hidden due to author-created content.
>
> Success Criterion 2.4.12 Focus Not Obscured (Enhanced)
>
> Focus Not Obscured (Enhanced) (Level AAA)
>
> no part of the component is hidden by author-created content.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 固定ヘッダー・固定フッター・Cookie バナーの下に焦点が完全に隠れない。完全に隠れないことが AA、一部も隠れないことは AAA（2.4.12）。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用

### S023 W3C WCAG 2.2（2.4.13 Focus Appearance, Level AAA, 2.2 で追加）

> When the keyboard focus indicator is visible, an area of the focus indicator meets all the following:
>
> is at least as large as the area of a 2 CSS pixel thick perimeter of the unfocused component or sub-component, and
>
> has a contrast ratio of at least 3:1 between the same pixels in the focused and unfocused states.

- 媒体・日付: W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024（初版 2023-10-05）
- URL: https://www.w3.org/TR/WCAG22/ / https://www.w3.org/TR/2024/REC-WCAG22-20241212/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値（出典あり）: 2 CSS px の外周相当の面積、焦点前後で 3:1。AAA であり AA の要件ではない。焦点の見た目を設計するときの目標値に使う。 ライセンス: W3C Document License（TR の仕様。末尾の document use の表記）。短い逐語引用
