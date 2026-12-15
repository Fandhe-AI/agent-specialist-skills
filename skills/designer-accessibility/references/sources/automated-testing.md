# designer-accessibility 出典台帳: 自動検査とその限界

`sources.md` から主題別に分けた出典台帳の一部（S129〜S145 の 17 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 自動検査とその限界

### S129 Mehmet Duran（GOV.UK Accessibility blog）

> We found that a large proportion of the barriers we created weren’t picked up by any of the 10 tools we tested – 29% in fact. Of the 143 barriers we created, a total of 42 were missed by all of the tools we tested.

- 媒体・日付: accessibility.blog.gov.uk, 2017-02-24（What we found when we tested tools on the world's least-accessible webpage）
- URL: https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: GDS が意図的に 143 件の障壁を仕込んだ検証ページで 10 ツールを試した結果。2017 年時点の数値。GOV.UK のページは Open Government Licence v3.0（ページ末尾の表示で確認）。後の監査ページ（S131）は 142 件・13 ツールで数値が異なる

### S130 Mehmet Duran（GOV.UK Accessibility blog）

> A good analogy is to think of a testing tool as like using a spellchecker.

- 媒体・日付: accessibility.blog.gov.uk, 2017-02-24
- URL: https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自動検査をスペルチェッカーにたとえる。合格＝アクセシブルではないことの説明に使う

### S131 GDS（accessibility-tool-audit）

> We deliberately introduced 142 accessibility barriers to a page of content, and ran them through 13 automated tools.

- 媒体・日付: alphagov.github.io/accessibility-tool-audit, last updated 13 April 2018
- URL: https://alphagov.github.io/accessibility-tool-audit/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 2018 年時点で最良のツールでも 40%、手動確認の促しを含めて 50% と同ページに記載。ツール名と版は同ページの表による。2017 年のブログ（S129）と件数・ツール数が異なる点は両方を記す

### S132 Deque Systems（プレスリリース）

> Deque found that, on average, 57 percent of accessibility issues were completely covered by this automated testing.

- 媒体・日付: deque.com, 2021-03-10
- URL: https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ベンダー自身の主張。2,000 件超の監査・約 30 万件の課題を件数ベースで数えた割合（達成基準の数ではない）と同ページに記載。著作権は Deque。短い引用に留める

### S133 Deque Systems（プレスリリースの地の文）

> is much higher than the widely-accepted belief that automated accessibility testing only provides 20-30 percent of coverage.

- 媒体・日付: deque.com, 2021-03-10
- URL: https://www.deque.com/blog/automated-testing-study-identifies-57-percent-of-digital-accessibility-issues/
- 取得日: 2026-11-16
- 検証区分: R
- 備考: 「自動検査は 20〜30%」という通説の存在を Deque が述べた地の文。通説そのものの一次出典ではない（未検証・伝聞の節を参照）

### S134 Adrian Roselli

> Automated accessibility testing tools cannot test 100% of WCAG.

- 媒体・日付: adrianroselli.com, 2023-01-19 初出・2026-09-21 更新（Comparing Manual and Free Automated WCAG Reviews）
- URL: https://adrianroselli.com/2023/01/comparing-manual-and-free-automated-wcag-reviews.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の文。性質は論評。2023-01-14 に WCAG 2.1 A/AA で axe DevTools v4.47.0（axe-core v4.6.2）、ARC v5.4.2、WAVE v3.2.2.0、EAAC v3.1.42.9999 と手動確認を比べた。個人のブログ。ライセンス表示なし。短い引用に留める

### S135 Adrian Roselli

> In my manual review I found almost seven-and-a-half times (7½×) more issues than the tool with the next highest set of found issuess across three times (3×) as many Success Criteria.

- 媒体・日付: adrianroselli.com, 2023-01-19 初出・2026-09-21 更新
- URL: https://adrianroselli.com/2023/01/comparing-manual-and-free-automated-wcag-reviews.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 原文の誤記 issuess をそのまま残した。1 ページ・1 人の検証者・2023 年 1 月の版の結果で、一般化できる率ではない

### S136 WebAIM（The WebAIM Million 2026）

> Absence of detected errors does not indicate that a page is accessible or conformant.

- 媒体・日付: webaim.org/projects/million, 2026 年版（2026 年 2 月のデータ、Last updated 2026-03-30） ／ WebAIM「The WebAIM Million」2026 年版（2026 年 2 月の計測）
- URL: https://webaim.org/projects/million/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 上位 100 万ページのホームを自動検査した年次報告。検出 0 件でもアクセシブルとは限らないという但し書き。著作権は WebAIM。ライセンス表示なし。短い引用に留める ／ 上位 100 万サイトのトップページを自動検査した結果。ページ平均の検出エラー 56.1、WCAG 2 の検出可能な失敗があるページ 95.9%（2025 年 94.8%）。どれも自動検出できた範囲の数値。

### S137 W3C WAI（Selecting Web Accessibility Evaluation Tools）

> Web accessibility evaluation tools can not determine accessibility, they can only assist in doing so.

- 媒体・日付: w3.org/WAI, Updated 13 May 2024
- URL: https://www.w3.org/WAI/test-evaluate/tools/selecting/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S138 W3C WAI（Easy Checks – A First Review, Draft Update）

> These checks cover just a few accessibility issues and are designed to be quick and easy, rather than exhaustive. A web page could seem to pass these checks, yet still have significant accessibility barriers.

- 媒体・日付: w3.org/WAI, Updated 21 March 2024（Draft Update）
- URL: https://www.w3.org/WAI/test-evaluate/easy-checks/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 簡易点検の限界。最初の点検の材料に使い、合格の根拠にしない。W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S139 W3C（WCAG-EM, Group Note）

> This document describes a methodology with a step-by-step process to evaluate how well digital products conform to Web Content Accessibility Guidelines (WCAG) 2.

- 媒体・日付: W3C Group Note, 2026-07-23
- URL: https://www.w3.org/TR/WCAG-EM/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 適合評価の手順書。範囲の決定・抽出・評価・報告の手順。法的な適合判断は、この台帳の対象外。W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S140 WebAIM（Survey of Web Accessibility Practitioners #3: 自動検査で見つかる割合の見立て）

> Only 17.6% of respondents indicate that 50% or more of accessibility issues can be detected by automated testing.

- 媒体・日付: WebAIM、2021 年 1 月実施の実務者調査（回答 758 件）
- URL: https://webaim.org/projects/practitionersurvey3/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 実務者の見立てであり、自動検査の検出率を測った値ではない。同調査で「訴訟や OCR への申し立てを受けたことがある」は全体で 19.5%（企業 20.7%、教育 38.8%）

### S141 Chrome for Developers（Lighthouse accessibility scoring）

> The Lighthouse Accessibility score is a weighted average of all accessibility audits. Weighting is based on axe user impact assessments. Each accessibility audit is pass or fail.

- 媒体・日付: developer.chrome.com「Lighthouse accessibility scoring」
- URL: https://developer.chrome.com/docs/lighthouse/accessibility/scoring
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 手動確認の監査は「don't affect your score」。スコアは自動で判定できる項目の加重平均に過ぎないことの根拠

### S142 Manuel Matuzović（Lighthouse 満点の、最も使えないサイト）

> It's about us developers and our responsibility to not thoughtlessly rely on automatic testing.

- 媒体・日付: 個人ブログ matuzo.at、2019-05-31
- URL: https://www.matuzo.at/blog/building-the-most-inaccessible-site-possible-with-a-perfect-lighthouse-score/
- 取得日: 2026-11-16
- 検証区分: C
- 備考: Lighthouse のアクセシビリティ 100 点のまま使えないページを作ってみせた論考。「Scores indicate the quality of our apps and sites, but we must not trust these numbers thoughtlessly.」とも書く。2019 年の Lighthouse が対象で、今の版の挙動は別に確かめる

### S143 W3C WAI（Selecting Web Accessibility Evaluation Tools: 自動化できない検査）

> Some accessibility checks just cannot be automated and require manual intervention.

- 媒体・日付: W3C WAI「Selecting Web Accessibility Evaluation Tools」
- URL: https://www.w3.org/WAI/test-evaluate/tools/selecting/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 検査ツールの限界を標準側が書いた箇所

### S144 W3C WAI（Selecting Web Accessibility Evaluation Tools: ツールの言うことに頼りすぎない）

> avoid relying too much on what tools say over addressing the real-life experience of website users

- 媒体・日付: W3C WAI「Selecting Web Accessibility Evaluation Tools」
- URL: https://www.w3.org/WAI/test-evaluate/tools/selecting/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: S142・S218 と並べて、検査結果と利用体験の差を述べる根拠

### S145 WebAIM（The WebAIM Million 2026: ARIA とエラー数の相関）

> This does not necessarily mean that ARIA introduced these errors

- 媒体・日付: WebAIM「The WebAIM Million」2026 年版（2026 年 2 月の計測）
- URL: https://webaim.org/projects/million/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ARIA のあるページは平均 59.1、無いページは 42 の検出エラー。ARIA の menu（role="menu"）があるページは 5.7% で、そのうち 22% が必要なマークアップと操作を欠いていた。いずれも相関であり、WebAIM 自身が因果と限らないと断っている（ページはより複雑でもある）。フレームワーク別の平均エラー数も同様に相関として扱う
