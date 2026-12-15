# designer-accessibility 出典台帳: 批判・限界・オーバーレイ

`sources.md` から主題別に分けた出典台帳の一部（S218〜S229 の 12 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 批判・限界・オーバーレイ

### S218 W3C WAI（Accessibility, Usability, and Inclusion: チェックリスト化）

> Yet when designers, developers, and project managers approach accessibility as a checklist to meet these standards, the focus is only on the technical aspects of accessibility. As a result, the human interaction aspect is often lost, and accessibility is not achieved.

- 媒体・日付: W3C WAI「Accessibility, Usability, and Inclusion」
- URL: https://www.w3.org/WAI/fundamentals/accessibility-usability-inclusion/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 標準の策定側がチェックリスト主義の限界を書いた箇所

### S219 W3C WAI（Accessibility, Usability, and Inclusion: ユーザビリティ研究の盲点）

> usability practice and research often does not consider the needs of people with disabilities

- 媒体・日付: W3C WAI「Accessibility, Usability, and Inclusion」
- URL: https://www.w3.org/WAI/fundamentals/accessibility-usability-inclusion/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同ページは「Keeping accessibility focused on disabilities encourages research」とも書き、アクセシビリティを使いやすさ一般に溶かさない理由を示す

### S220 W3C WAI（Accessibility, Usability, and Inclusion: 使いやすさの手法だけでは足りない）

> usability processes and user involvement alone cannot address all accessibility issues

- 媒体・日付: W3C WAI「Accessibility, Usability, and Inclusion」
- URL: https://www.w3.org/WAI/fundamentals/accessibility-usability-inclusion/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 標準（技術要件）と利用者の関与の両方が要る、という WAI の立場

### S221 Overlay Fact Sheet（オーバーレイへの批判声明）

> No overlay product on the market can cause a website to become fully compliant with any existing accessibility standard and therefore cannot eliminate legal risk.

- 媒体・日付: overlayfactsheet.com（日付表示はページ内に見つからず）
- URL: https://overlayfactsheet.com/en/
- 取得日: 2026-11-16
- 検証区分: C
- 備考: 実務者が署名する批判声明。逐語は照合済み。ページ中の「In their own words」は利用者の投稿の引用で、声明の地の文ではないので事実として使わない。ページ内の数値（WebAIM 調査）は原典 S222 を引く。ライセンス表示はページ内に見つからず（未確認）

### S222 WebAIM（Survey of Web Accessibility Practitioners #3: オーバーレイの評価）

> A strong majority (67%) of respondents rate these tools as not at all or not very effective. Respondents with disabilities were even less favorable with 72%
>
> In January 2021, WebAIM conducted a survey of web accessibility practitioners. We received 758 valid responses to this survey.

- 媒体・日付: WebAIM、2021 年 1 月実施の実務者調査（回答 758 件）
- URL: https://webaim.org/projects/practitionersurvey3/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自己選択の回答者による調査で、母集団の代表ではない。数値は「2021 年・実務者 758 人の回答」として使う

### S223 米連邦取引委員会 FTC（accessiBe への命令案）

> accessWidget did not make all user websites WCAG-compliant and these claims were therefore false, misleading, or unsubstantiated

- 媒体・日付: FTC プレスリリース、2025-01-03
- URL: https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-order-requires-online-marketer-pay-1-million-deceptive-claims-its-ai-product-could-make-websites
- URL（原稿）: https://web.archive.org/web/20260115065526/https://www.ftc.gov/news-events/news/press-releases/2025/01/ftc-order-requires-online-marketer-pay-1-million-deceptive-claims-its-ai-product-could-make-websites
- 取得日: 2026-11-16
- 検証区分: A
- 備考: FTC の申し立て（allegation）の記述であり、違法性は判断しない。命令案は 100 万ドルの支払いを含む。直接取得は 404 のため Wayback の時刻入りコピー

### S224 FTC（accessiBe への最終命令）

> The final order bars accessiBe from representing that its automated products can make any website WCAG-compliant
>
> The Federal Trade Commission has approved a final consent order against accessiBe Inc. and accessiBe Ltd.

- 媒体・日付: FTC プレスリリース、2025-04-22
- URL: https://www.ftc.gov/news-events/news/press-releases/2025/04/ftc-approves-final-order-requiring-accessibe-pay-1-million
- URL（原稿）: https://web.archive.org/web/20251210093640/https://www.ftc.gov/news-events/news/press-releases/2025/04/ftc-approves-final-order-requiring-accessibe-pay-1-million
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 「the Commission voted 3-0 to approve the final consent order」。命令の法的な意味は判断しない

### S225 Power, Freire, Petrie, Swallow（CHI 2012「Guidelines are only half of the story」）

> only 50.4% of the problems encountered by users were covered by Success Criteria in the Web Content Accessibility Guidelines 2.0 (WCAG 2.0)

- 媒体・日付: Proceedings of CHI 2012（ACM）。取得したのは firah.org に置かれた PDF
- URL: https://www.firah.org/upload/notices3/2012/2207676-2207736.pdf
- 取得日: 2026-11-16
- 検証区分: B
- 備考: 全盲の利用者 32 人・16 サイト・1383 件の問題の調査。第三者サイトの PDF なので B。2 段組の混ざりを避けるため `-layout` なしで抽出し直し、連続した箇所だけを照合した。対象は WCAG 2.0 と全盲の利用者に限られる

### S226 W3C WCAG WG wiki（Laura Carlson による S225 の検討）

> presents several usability issues as accessibility issues

- 媒体・日付: W3C WAI GL wiki「Review: Guidelines are only half of the story」
- URL: https://www.w3.org/WAI/GL/wiki/Review:_Guidelines_are_only_half_of_the_story
- 取得日: 2026-11-16
- 検証区分: C
- 備考: S225 への反論側の読み。wiki は作業部会の合意を必ずしも表さないとページ自体が断っている。S225 の数値を引くときはこの反論も併記する。 ライセンス未確認（2026-11-23 に取得した次のページの HTML にライセンスへの直接のリンクが無い: https://www.w3.org/WAI/GL/wiki/Review:_Guidelines_are_only_half_of_the_story）。

### S227 Liz Jackson, Alex Haagaard, Rua Williams（Disability Dongle）

> designs or technologies “for” disabled people garner mainstream attention and accolades despite valid concerns disabled people have about them

- 媒体・日付: CASTAC「Platypus」ブログ、2022-04-19
- URL: https://blog.castac.org/2022/04/disability-dongle/
- 取得日: 2026-11-16
- 検証区分: C
- 備考: 「I created the term "Disability Dongle" in 2019」と Jackson が書く。2019 年の Medium の原投稿は 403（Wayback も 403）で未取得。ライセンス表示は取得物で確かめていない

### S228 Sarah Horton（Frontiers in Computer Science の意見論文）

> Empathy cannot be relied on to sustain quality attention to accessibility in technology companies and professionals.

- 媒体・日付: Front. Comput. Sci., 2021-04-28、「Empathy Cannot Sustain Action in Technology Accessibility」、doi:10.3389/fcomp.2021.617044
- URL: https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2021.617044/full
- 取得日: 2026-11-16
- 検証区分: C
- 備考: CC BY の意見論文。共感演習を組織の継続的な取り組みの代わりにしない、という立論

### S229 Bennett & Rosner（CHI 2019。S228 による二次引用）

> Empathy exercises of simulation or persona creation may help designers distance themselves from disabled people, framing the disabled identity as one distinct and non-overlapping with that of the designer.

- 媒体・日付: Cynthia L. Bennett, Daniela K. Rosner「The Promise of Empathy: Design, Disability, and Knowing the "Other"」CHI 2019。S228 に引用された文
- URL: https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2021.617044/full
- 取得日: 2026-11-16
- 検証区分: B
- 備考: Bennett & Rosner の言葉としては二次引用なので B。ACM DL の原典 PDF は 403 で未取得。readkong の転載は抽出が崩れており照合に使わない。make4all の PDF は別の論文（Motahar ら 2023）なので根拠にしない
