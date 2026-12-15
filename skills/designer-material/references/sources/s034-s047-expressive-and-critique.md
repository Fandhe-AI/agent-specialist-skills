# designer-material 出典台帳: Material 3 Expressive と批判（S34〜S47）

[sources.md](../sources.md) から分けた台帳の一部。S34〜S47 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S34 Google Design「Better, Easier, Emotional UX」（Material 3 Expressive の研究）

> Back in 2022, our research intern was studying user sentiment toward Material Design in Google apps. After mentioning her initial findings to colleagues in a Munich beer hall, she sparked a team-wide design debate: Why did all these apps look so similar? So boring?

> Material 3 Expressive was born out of research — not in the 41 shades of blue kind of way, which delegated design decisions to data, but in a collaborative inquiry spanning research, design, and engineering.

- 媒体・日付: 2025 年（ページに日付表示なし。Google I/O 2025 の時期。本文の「At last year’s Google I/O」から推定）
- URL: https://design.google/library/expressive-material-design-google-research
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Google 自身が「なぜどのアプリも似ているのか、退屈なのか」という問いが Expressive の出発点だったと述べる。画一化批判への公式の認識。「41 shades of blue」への言及は、データに委ねる設計への対比。この記事は Google の研究の自己報告で、独立の検証ではない。

### S35 Google Design「Better, Easier, Emotional UX」（規模と好み）

> Through 46 separate research studies with hundreds of designs, and more than 18,000 participants from around the world, we’ve fine tuned a system that’s both beautiful and highly usable.

> The fundamental parts of expressive design are the use of color, shape, size, motion, and containment.

> We found that well-applied, expressive design is strongly preferred by people of all ages, with that preference being particularly strong — up to 87% — among 18-to-24-year-olds.

- 媒体・日付: 2025 年（上記と同じ）
- URL: https://design.google/library/expressive-material-design-google-research
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 46 件の研究・18,000 人超という規模と「最大 87%」の好み。87% は 18〜24 歳の層に限った数字で、全体の割合ではない。本文は全年齢でネットで好まれたとするが、全体の値は出していない。

### S36 Google Design「Better, Easier, Emotional UX」（4 倍速）

> Participants were able to spot key UI elements up to four times faster in the M3 Expressive designs

> We’ve seen many apps achieve these levels of improvement, which extend beyond eye-fixation times.

> When participants were asked to “send the email,” their eyes saw the button four times faster in the expressive design.

- 媒体・日付: 2025 年（上記と同じ）
- URL: https://design.google/library/expressive-material-design-google-research
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ブログは、主要な UI 要素を見つけるまでの視線の時間が「最大 4 倍」速いと書き、「多くのアプリで同程度の改善を見た」とも書く。メールアプリの Send ボタン（大きくし、キーボードの直上に置き、secondary 色にした版）は図示された事例で、全体の値ではない。CHI ’26 の要旨（S39）は 48 人・10 アプリで注視が 33% 速いとする。ブログの「最大」と要旨の全体の値は、どちらも視線の指標だが、同じ研究かどうかは両者とも明記しておらず、直接比べられない（本 skill の注記）。

### S37 Google Design「Better, Easier, Emotional UX」（限界と注意）

> What works in a media player or email app might not be suitable for something like a banking interface.

> No amount of expressive design will beat basic functionality.

> removing text labels from email actions resulted in decreased usability

> For a playlist, we replaced the familiar vertically scrolling list of songs with images from album art arranged helter-skelter. While users reported the interface looked modern and exciting, usability scores suffered.

- 媒体・日付: 2025 年（上記と同じ）
- URL: https://design.google/library/expressive-material-design-google-research
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Google 自身の注意書き。文脈で適否が変わる、基本機能に勝る表現は無い、ラベルを外すと使いやすさが下がった。実験した「アルバムアートを散らしたプレイリスト」は新しく見えたが使いやすさは下がった（4 番目の引用）。Expressive を採る側の誤用防止に使える。

### S38 Google Design「Better, Easier, Emotional UX」（少数派と慣れ）

> While there was broad appeal for vibrant, expressive design, a strong minority of users preferred calmer, less intense versions.

> it was impacted by users’ lack of familiarity

- 媒体・日付: 2025 年（上記と同じ）
- URL: https://design.google/library/expressive-material-design-google-research
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 「穏やかな版を好む強い少数派」がいたこと、慣れの不足が結果に影響したこと。好みの分布は一様でない。

### S39 Bentley ほか「Usability Hasn’t Peaked」（CHI ’26 論文の要旨、Google Research）

> Through a study with 48 diverse participants completing tasks in 10 different applications, we found that in designs created following Material 3 Expressive guidelines, users fixated on the correct screen element for a task 33% faster, completed tasks 20% faster

> compared to versions designed using the previous Material design system

> highlighting risks of added flexibility.

- 媒体・日付: CHI ’26（2026-04-13〜17、バルセロナ）
- URL: https://research.google/pubs/usability-hasnt-peaked-exploring-how-expressive-design-overcomes-the-usability-plateau/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 査読付き学会（CHI ’26）の要旨。48 人・10 アプリ、旧 Material 比で注視 33% 速、課題完了 20% 速、評価も肯定的。著者は Google 所属で、独立の追試ではない（本 skill の注記）。比較対象は「旧 Material のデザイン」で、他社（iOS 流）との比較ではない。要旨のみ取得し、本文・統計の詳細は未取得。

### S40 Vanessa Cho（Google Design VP、Dezeen のインタビュー）

> In one of our studies, we asked participants to evaluate what we considered the outer limits — totally wild and way-too-playful designs,” she said. “We were surprised when those were the participants’ preferred screens.

- 媒体・日付: 2025-05-28
- URL: https://www.dezeen.com/2025/05/28/google-ushers-in-age-of-expressive-interfaces-with-material-design-update/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 記者署名記事（Rima Sabina Aouf）内の発言。Expressive の方向を決めた研究の 1 つで、「やりすぎ」の案が好まれたという Google 側の説明。同記事は Expressive を「Material の第 4 の更新」と書き、S42 の Fast Company（第 3 の大改訂）と数え方が異なる。

### S41 Dezeen, Rima Sabina Aouf（地の文）

> Material 3 Expressive is the fourth update to Google’s Material Design system

> 2021’s Material Design 3, sometimes called Material You

- 媒体・日付: 2025-05-28
- URL: https://www.dezeen.com/2025/05/28/google-ushers-in-age-of-expressive-interfaces-with-material-design-update/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 記者の地の文。Material の版の数え方は媒体で異なる（Fast Company は「第 3 の大改訂」）。公式の版の数え方は取得範囲に無い。「M3 Expressive は第何版」と断定しない根拠。同記事は M3（2021）を「Material You とも呼ばれる」と書く（記者の整理）。

### S42 Fast Company, Mark Wilson（地の文）

> it’s introducing its third major revision to the system.

> In the years since, Material Design veered from its ambitious roots.

- 媒体・日付: 2025-05-13（本文は Wayback 2026-01-13 の保存コピー）
- URL: https://web.archive.org/web/20260113112817/https://www.fastcompany.com/91333562/google-maximalist-new-material-design-kit
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 記者の地の文・評価。Material の歴史の語り（初版の野心から personalization、そして maximal へ）は記者の整理で、Google の見解ではない。

### S43 Gizmodo, Raymond Wong（レビュー）

> I have my concerns about usability, though.

> I could see many users also looking at Material 3 Expressive and feeling it’s cluttered and more difficult to discern what is a button and what isn’t.

- 媒体・日付: 2025-05-13
- URL: https://gizmodo.com/android-16s-huge-visual-redesign-is-definitely-funky-but-is-it-more-usable-2000601566
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 発表直後の批評家の懸念（雑然・ボタンの見分けにくさ）。実機・利用者での検証ではなく、見た目からの推測と本人も述べる。因果の主張は確認していない。

### S44 Carrie Cousins, Web Designer Depot「Is Material Design killing the Web?」

> Material Design evolved from flat design, where not all user interface elements had clearly defined roles in the scope of the design.

> most applications using Material Design look like they may have come from the same box

> It’s not Material Design that’s killing the web, it’s lazy designers.

- 媒体・日付: 2015-10-22
- URL: https://webdesignerdepot.com/is-material-design-killing-the-web/
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 画一化の批判（Material の厳密な規則が似た見た目を生む）と、結論は「怠惰なデザイナーの問題」という両面。批判と擁護が 1 本の記事に同居しているので、片側だけを引かない。

### S45 Truly Deeply（ブランドエージェンシー）「Google’s Material design promotes uniformity」

> I can’t help but feel they are locking the platform into uniformity.

> it’s at the expense of homogenising the design and killing differentiating experience and therefore brand.

- 媒体・日付: 2018-05（URL の年月。本文に日付表示なし。Material Theming 発表直後の時期）
- URL: https://www.trulydeeply.com.au/2018/05/googles-material-design-promotes-uniformity/
- 取得日: 2026-11-15
- 検証区分: C
- 備考: ブランド側の批判。発表動画を見た印象にとどまり、検証はしていない。ブランドの差別化を重視する立場の主張。

### S46 Jason Snell, Macworld「Google is making the same mistake now that Microsoft did in the 90s」

> Just as Word 6 inflicted Windows conventions on Mac users, Google’s iOS apps inflict Android on iOS users.

- 媒体・日付: 2016-05-26
- URL: https://www.macworld.com/article/228087/google-is-making-the-same-mistake-now-that-microsoft-did-in-the-90s.html
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 批判の軸は「画一」ではなく「プラットフォームの慣習との不一致」（iOS アプリが Material になる）。Apple 側の論者の意見で、Apple 利用者の視点に偏る。Google 側は「どこでも同じ体験」の一貫性を理由に挙げる、と同記事が反論として紹介する。

### S47 Jason Snell, Macworld（Duarte の発言の言い換え）

> A couple of years ago, Google design chief Matias Duarte declared that using nonstandard icons on iOS was fine, because it was “part of Google’s brand.”

- 媒体・日付: 2016-05-26
- URL: https://www.macworld.com/article/228087/google-is-making-the-same-mistake-now-that-microsoft-did-in-the-90s.html
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 記者による Duarte の発言の要約。引用符内の語句の原典（発言の日付・媒体）は未確認。Duarte の発言として引用しない。
