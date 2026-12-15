# designer-accessibility 出典台帳: 認知・動き・色覚・低視力・障害のある利用者との評価

`sources.md` から主題別に分けた出典台帳の一部（S177〜S200 の 24 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 認知・動き・色覚・低視力

### S177 W3C（Making Content Usable for People with Cognitive and Learning Disabilities）

> Following this guidance is not required for conformance to WCAG

- 媒体・日付: W3C Working Group Note, 2021-04-29
- URL: https://www.w3.org/TR/coga-usable/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: WCAG の適合要件ではない補足文書であること。目的は 8 つ（例: Objective 6: Ensure Processes Do Not Rely on Memory）

### S178 W3C（Understanding SC 3.3.8 Accessible Authentication (Minimum)）

> memorizing a username and password places a very high or impossible burden upon people with certain cognitive disabilities

- 媒体・日付: w3.org/WAI/WCAG22/Understanding, Updated 2026-09-06
- URL: https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 認証画面の実務の観点だけで使う（基準の解釈・適合判断は、この台帳の対象外）。W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S179 W3C（Understanding SC 3.3.8）

> support for password entry by password managers to reduce memory need, and copy and paste to reduce the cognitive burden of re-typing.

- 媒体・日付: w3.org/WAI/WCAG22/Understanding, Updated 2026-09-06
- URL: https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: パスワード管理ツールと貼り付けを妨げない。GOV.UK（S151）・デジタル庁（S165）と一致

### S180 W3C（Accessibility Requirements for People with Low Vision, FPWD）

> If the place where they are reading (called “point of regard”) changes much, they lose their place and, especially with a small visible area and large text, it can be very difficult to find their place again.

- 媒体・日付: W3C First Public Working Draft, 2016-03-17
- URL: https://www.w3.org/TR/low-vision-needs/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 拡大時に読んでいる位置を失う問題。2016 年の草案で、勧告ではない。W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S181 W3C（Accessibility Requirements for People with Low Vision, FPWD）

> Dialog boxes and other such pop-up messages appear over the users point of regard.

- 媒体・日付: W3C First Public Working Draft, 2016-03-17
- URL: https://www.w3.org/TR/low-vision-needs/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ダイアログ・通知の出る位置。ラベルと入力欄・入力とフィードバックを近くに置くことも同節にある

### S182 W3C（Understanding SC 1.4.10 Reflow）

> 320 CSS pixels is equivalent to a starting viewport width of 1280 CSS pixels wide at 400% zoom.

- 媒体・日付: w3.org/WAI/WCAG22/Understanding, Updated 2026-10-04
- URL: https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 拡大の確かめ方の数値（出典あり）。SmartHR（S247）は 1280×800 で 200% を基準にしており、目的が違う

### S183 W3C（Understanding SC 1.4.12 Text Spacing）

> Content is not required to use these text spacing values. The requirement is to ensure that when a user overrides the authored text spacing, content or functionality is not lost.

- 媒体・日付: w3.org/WAI/WCAG22/Understanding, Updated 2025-10-01
- URL: https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 利用者が字間・行間を上書きしても崩れないかを確かめる。同ページは日本語のように段落後の空きを使わない言語にも触れる

### S184 W3C（Understanding SC 1.4.11 Non-text Contrast）

> Low contrast controls are more difficult to perceive, and may be completely missed by people with a visual impairment.

- 媒体・日付: w3.org/WAI/WCAG22/Understanding, Updated 2026-10-04
- URL: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 部品の境界・状態表示のコントラストを確かめる理由

### S185 W3C（Understanding SC 1.4.1 Use of Color）

> People with partial sight often experience limited color vision, and many older users do not see color well.

- 媒体・日付: w3.org/WAI/WCAG22/Understanding, Updated 2025-09-16
- URL: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 色だけで区別しない理由（色覚の型だけではない）

### S186 W3C（Understanding SC 2.3.3 Animation from Interactions）

> Vestibular (inner ear) disorder reactions include dizziness, nausea and headaches.

- 媒体・日付: w3.org/WAI/WCAG22/Understanding, Updated 2025-09-16
- URL: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 動きを減らす設定を確かめる理由。視差効果に触れる

### S187 James Craig（WebKit blog, Responsive Design for Motion）

> was added in iOS 7 to allow users the ability to disable parallax and app launching animations

- 媒体・日付: webkit.org/blog/7551, 2017-05-15
- URL: https://webkit.org/blog/7551/responsive-design-for-motion/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Reduce Motion の由来。iOS の公開 API は 2014 年、macOS は 2016 年と同記事にある。著作権は Apple / WebKit。短い引用に留める

### S188 Val Head（A List Apart）

> Even Apple discovered this the hard way when the animated transitions in iOS 7 started making some people sick.

- 媒体・日付: alistapart.com, 2015-09-08（2020-04-30 更新）
- URL: https://alistapart.com/article/designing-safer-web-animation-for-motion-sensitivity/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の文。性質は論評（iOS 7 の遷移で気分が悪くなった人がいたという筆者の記述で、Apple の発表ではない）。著作権は A List Apart と筆者。短い引用に留める

### S189 デジタル庁デザインシステム（色のアクセシビリティ）

> こうした色弱の特性をもつ人は全国に約290万人いると推定されています。

- 媒体・日付: design.digital.go.jp/dads, 2026-08-05 更新
- URL: https://design.digital.go.jp/dads/foundations/color/accessibility/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 推定値の一次出典は同ページで未確認。CUDO（S190）は 320 万人以上としており、数値が一致しない。文字の大きさにかかわらず 4.5:1 を適用する方針も同ページにある。デジタル庁デザインシステム（β）。デジタル庁のコンテンツは公共データ利用規約（PDL1.0）で出典の記載が必要（https://www.digital.go.jp/copyright-policy で確認）。公式の Markdown 版（https://design.digital.go.jp/dads/dads-markdown-20261021.zip 、2026-10-21 版。リソースのページで配布）の同じ文書にも照合文字列があることを確かめた。zip のため公開ページで照合する

### S190 NPO 法人カラーユニバーサルデザイン機構（CUDO、色覚型と特徴）

> 「P型・D型」は、日本の場合は男性の約20人に1人、女性の約500人に1人、日本全体では320万人以上いるとされています。

- 媒体・日付: cudo.jp/?page_id=540（日付表示なし）
- URL: https://cudo.jp/?page_id=540
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 当事者団体による推定の紹介。調査の一次出典は同ページに無い。デジタル庁（S189）の約 290 万人と異なる。著作権は CUDO。短い引用に留める

## 障害のある利用者との評価と設計の引き継ぎ

### S191 W3C WAI（Involving Users in Evaluating Web Accessibility）

> Unfortunately many approach accessibility just as a checklist. This risks missing the real purpose of accessibility - the user experience.

- 媒体・日付: w3.org/WAI, Updated 30 April 2024（first published 2005-11）
- URL: https://www.w3.org/WAI/test-evaluate/involving-users/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S192 W3C WAI（Involving Users in Evaluating Web Accessibility）

> Results from only a couple of people with disabilities cannot be generalized to apply to all people with similar disabilities or people with other disabilities.

- 媒体・日付: w3.org/WAI, Updated 30 April 2024
- URL: https://www.w3.org/WAI/test-evaluate/involving-users/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 少人数の結果を一般化しない

### S193 GOV.UK Service Manual（Running research sessions with people with disabilities）

> If your participants need to use assistive technology, ask them to bring it with them. This is because it’s hard to recreate someone’s personal settings on a different device.

- 媒体・日付: gov.uk/service-manual, published 2017-10-03
- URL: https://www.gov.uk/service-manual/user-research/running-research-sessions-with-people-with-disabilities
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 本人の機器と設定で試す理由。GOV.UK のページは Open Government Licence v3.0（ページ末尾の表示で確認）

### S194 GOV.UK Service Manual（Find user research participants）

> Finding disabled participants or participants who use assistive technology might take more time. You should allow up to a month to find participants.

- 媒体・日付: gov.uk/service-manual, published 2016-03-01・updated 2026-09-22
- URL: https://www.gov.uk/service-manual/user-research/find-user-research-participants
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 募集期間の目安（出典あり: 最大 1 か月）

### S195 GOV.UK Service Manual（Find user research participants）

> If you’re recruiting participants with less common cognitive disabilities, establish contact with organisations at least 6 to 8 weeks before usability testing.

- 媒体・日付: gov.uk/service-manual, updated 2026-09-22
- URL: https://www.gov.uk/service-manual/user-research/find-user-research-participants
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 認知障害のある参加者の募集の前倒し（出典あり: 6〜8 週間前）。同ページは謝礼を冒頭に渡すこと、介助者・タクシー・手話通訳の費用にも触れる

### S196 GOV.UK Service Manual（Find user research participants）

> However you should avoid:
>
> using internal disabled users to test the usability of external services or systems

- 媒体・日付: gov.uk/service-manual, updated 2026-09-22
- URL: https://www.gov.uk/service-manual/user-research/find-user-research-participants
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 避けることの一覧の 1 項目。同じ一覧に over relying on the same participants continuously across different research projects もある。障害を自認しない利用者がいることも同ページに記載

### S197 W3C（Making Content Usable for People with Cognitive and Learning Disabilities）

> Allow the participant to bring a caregiver, family member, or friend to attend with them.

- 媒体・日付: W3C Working Group Note, 2021-04-29
- URL: https://www.w3.org/TR/coga-usable/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 認知・学習障害のある参加者との検証の違い。後見人がいる場合は本人と後見人の両方から同意を得るとも記載。W3C の文書（W3C Document License / WAI サイトの利用条件）。短い逐語引用は可

### S198 GitHub Annotation Toolkit（README）

> Annotations are notes included in design projects that help make the unseen explicit.

- 媒体・日付: GitHub github/annotation-toolkit, commit d7ff0574
- URL: https://github.com/github/annotation-toolkit/blob/d7ff0574f2fa77447634484a2d6e6633a92ab771/README.md
- URL（原稿）: https://raw.githubusercontent.com/github/annotation-toolkit/d7ff0574f2fa77447634484a2d6e6633a92ab771/README.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。原稿は github/annotation-toolkit（LICENSE.md: CC-BY-4.0）

### S199 GitHub Annotation Toolkit（Annotation theory）

> When our team did an analysis of GitHub's issues in May 2024, we found that **48% of all of audit issues** can be prevented in design.

- 媒体・日付: GitHub github/annotation-toolkit, commit d7ff0574（2024 年 5 月の分析と記載）
- URL: https://github.com/github/annotation-toolkit/blob/d7ff0574f2fa77447634484a2d6e6633a92ab771/deep-dives/annotation-theory.md
- URL（原稿）: https://raw.githubusercontent.com/github/annotation-toolkit/d7ff0574f2fa77447634484a2d6e6633a92ab771/deep-dives/annotation-theory.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。GitHub 社内の監査結果の分析で、同文書は注釈で防げるのは 40% とも記す。引用の ** は原稿の太字の記法。照合は太字の内側の文字列で行った。社内データで、他社に一般化できる率ではない

### S200 GitHub Annotation Toolkit（Best practices for hand-off）

> If you only do one of these four things, do this one!

- 媒体・日付: GitHub github/annotation-toolkit, commit d7ff0574
- URL: https://github.com/github/annotation-toolkit/blob/d7ff0574f2fa77447634484a2d6e6633a92ab771/deep-dives/best-practices-for-hand-off.md
- URL（原稿）: https://raw.githubusercontent.com/github/annotation-toolkit/d7ff0574f2fa77447634484a2d6e6633a92ab771/deep-dives/best-practices-for-hand-off.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 公開ページの本文でも照合文字列を確認した。引き渡しの打ち合わせを設けることを最優先とする。同文書は注釈で根本的にアクセシブルでない設計は直らないとも述べる
