# designer-interaction 出典台帳: 応答時間・動きの長さ（Nielsen・IBM・web.dev・NN/g・Material Web のトークン）（S01〜S29）

[sources.md](../sources.md) から分けた台帳の一部。S01〜S29 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

## 引用の台帳

### S01 Jakob Nielsen

> 0.1 second is about the limit for having the user feel that the system is reacting instantaneously, meaning that no special feedback is necessary except to display the result.

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 0.1 秒の限界。Nielsen は直前の文で、この助言を Miller 1968・Card ら 1991 から続くものとして述べる。Nielsen 自身の実験結果ではない

### S02 Jakob Nielsen

> 1.0 second is about the limit for the user's flow of thought to stay uninterrupted, even though the user will notice the delay. Normally, no special feedback is necessary during delays of more than 0.1 but less than 1.0 second, but the user does lose the feeling of operating directly on the data.

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1 秒の限界。0.1 秒を超えると「データを直接操作している感覚」が失われる

### S03 Jakob Nielsen

> 10 seconds is about the limit for keeping the user's attention focused on the dialogue. For longer delays, users will want to perform other tasks while waiting for the computer to finish, so they should be given feedback indicating when the computer expects to be done.

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 10 秒の限界。これを超える待ちには終了見込みのフィードバックを出す

### S04 Jakob Nielsen

> The basic advice regarding response times has been about the same for thirty years [Miller 1968; Card et al. 1991]:

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 3 つの限界の出自（Miller 1968・Card ら 1991）を Nielsen 自身が明記している箇所。「Nielsen の 3 つの限界」を新発見のように書かない根拠

### S05 Jakob Nielsen

> animations, to be timed according to a real-time clock rather than being timed as an indirect effect of the computer's execution speed

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: アニメーションは実時間の時計で計り、機種の速さに依存させない、という 1993 年の助言。固定フレーム数でなく時間で指定する根拠

### S06 Jakob Nielsen

> putting one up would violate the principle of display inertia (flashing changes on the screen so rapidly that the user cannot keep pace or feels stressed).

- 媒体・日付: Nielsen Norman Group「Response Times: The 3 Important Limits」（掲載日 1993-01-01。1993 年の著書 Usability Engineering 第 5 章の抜粋）（Web 版で追加された注）
- URL: https://www.nngroup.com/articles/response-times-3-important-limits/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2〜10 秒の処理に大げさな進捗表示を出すと、速すぎる画面変化でかえって負担になる（display inertia）。スケルトンやスピナーの出し過ぎへの警告に使える

### S07 Jakob Nielsen

> 0.1 second is the response time limit if you want users to feel like their actions are directly causing something to happen on the screen

- 媒体・日付: Nielsen Norman Group「Powers of 10: Time Scales in User Experience」2009-10-04
- URL: https://www.nngroup.com/articles/powers-of-10-time-scales-in-ux/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 0.1 秒を「自分の操作が画面を動かしている」錯覚（直接操作）の限界として説明する。メニューの展開の例つき

### S08 Jakob Nielsen

> new pages must display within 1 second for users to feel like they're navigating freely; any slower and they feel held back by the computer and don't click as readily.

- 媒体・日付: Nielsen Norman Group「Powers of 10: Time Scales in User Experience」2009-10-04
- URL: https://www.nngroup.com/articles/powers-of-10-time-scales-in-ux/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Web の画面遷移は 1 秒以内が目標。遅いと利用者は押しにくくなる、という Nielsen の見解（ページ遷移の演出の長さの上限に使う）

### S09 IBM（Doherty・Thadhani）

> psychologists such as Robert B Miller, then of IBM 's Poughkeepsie laboratory, argued that two seconds was the longest a person should wait for a response from the computer

- 媒体・日付: IBM「The Economic Value of Rapid Response Time」（Walter J. Doherty・Arvind J. Thadhani、1982。Computer History Museum 所蔵の OCR 走査 PDF）
- URL: https://archive.computerhistory.org/resources/access/text/2024/03/102751398-05-01-acc.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1982 年の IBM の報告が、Miller らの「2 秒が上限」を従来の通説として紹介する。OCR のため綴りや空白に崩れがある（本引用の範囲は読める）

### S10 IBM（Doherty・Thadhani）

> Thadhani found that a programmer executes about 180 transactions per hour.

- 媒体・日付: IBM「The Economic Value of Rapid Response Time」（Walter J. Doherty・Arvind J. Thadhani、1982。Computer History Museum 所蔵の OCR 走査 PDF）
- URL: https://archive.computerhistory.org/resources/access/text/2024/03/102751398-05-01-acc.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 応答 3 秒で 1 時間に約 180 件。続く本文は 0.3 秒で 371 件（106 % 増）と述べる。数値は 1980 年代の端末でのプログラマの作業の結果で、現在の画面操作へそのまま当てはめない

### S11 IBM（Doherty・Thadhani）

> With subsecond system response, the average programmer produced 14.4 function points per month, 58 percent more output than the 9.1 function points per month the average programmer had produced on the earlier project.

- 媒体・日付: IBM「The Economic Value of Rapid Response Time」（Walter J. Doherty・Arvind J. Thadhani、1982。Computer History Museum 所蔵の OCR 走査 PDF）
- URL: https://archive.computerhistory.org/resources/access/text/2024/03/102751398-05-01-acc.pdf
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1 秒未満の応答で、同じプログラマの生産量が 58 % 増えたという事例。OCR のため "14.4 function points" などの数値表記を使う場合は原文の走査で再確認する

### S12 Dave Rupert

> a sub-400 millisecond response time creates a dramatic increase in users’ interactions at all different skill levels.
> As illustrated by the chart, a sub-400 millisecond response time creates a dramatic increase in users’ interactions at all different skill levels.

- 媒体・日付: Dave Rupert「The Economic Value of Rapid Response Time」2015-06-15（ブログ）
- URL: https://daverupert.com/2015/06/doherty-threshold/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Rupert は 400 ms を、本文中の the chart（図）を根拠に述べる。取得できた IBM 報告の走査の本文（S09 と同じ文書）には 400 の語が無い。図が IBM 報告の図かは、ブログの本文から確認できない（図に由来する可能性は本 skill の推測）。ブログは 1982 年の報告を第三者が要約した文で、Doherty 本人の文ではない

### S13 Laws of UX（Jon Yablonski）

> Productivity soars when a computer and its users interact at a pace (<400ms) that ensures that neither has to wait on the other.

- 媒体・日付: Laws of UX「Doherty Threshold」（掲載日の記載なし。© 2026）
- URL: https://lawsofux.com/doherty-threshold/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: サイトの要約文（IBM の報告の冒頭の文をほぼそのまま引いたもの）に 400 ms を付けたもの。サイトは 1982 年の論文が「2 秒」の基準を「400 ms」に変えたと述べるが、取得できた IBM 報告の本文からは確認できなかった

### S14 Google（web.dev）

> 0 to 100 ms Respond to user actions within this time window and users feel like the result is immediate. Any longer, and the connection between action and reaction is broken.

- 媒体・日付: web.dev「Measure performance with the RAIL model」（最終更新 2020-06-10）
- URL: https://web.dev/articles/rail
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 応答 100 ms 以内で「即時」、0〜16 ms は滑らかな動き、1 秒超は集中が切れる、10 秒超は離脱。ページ自身が「Core Web Vitals が推奨で、閾値が異なる」と注記している

### S15 Google（web.dev）

> They perceive animations as smooth so long as 60 new frames are rendered every second. That's 16 ms per frame, including the time it takes for the browser to paint the new frame to the screen, leaving an app about 10 ms to produce a frame.

- 媒体・日付: web.dev「Measure performance with the RAIL model」（最終更新 2020-06-10）
- URL: https://web.dev/articles/rail
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 60 fps ＝ 1 フレーム 16 ms、実際に使えるのは約 10 ms。滑らかさの予算の根拠

### S16 Google（web.dev）

> Core Web Vitals is a newer initiative by Google to provide unified guidance for quality signals that are essential to delivering a great user experience on the web. It is the recommended approach for defining performance goals over RAIL, and has different thresholds than those detailed here.

- 媒体・日付: web.dev「Measure performance with the RAIL model」（最終更新 2020-06-10）
- URL: https://web.dev/articles/rail
- 取得日: 2026-11-15
- 検証区分: A
- 備考: RAIL より Core Web Vitals を推奨し、閾値が異なると、ページ自身が書いている注記。RAIL の数値を引くときは必ず併記する

### S17 Google（web.dev）

> pages should have a INP of 200 milliseconds or less.

- 媒体・日付: web.dev「Web Vitals」（公開 2020-05-04、最終更新 2024-10-31）
- URL: https://web.dev/articles/vitals
- 取得日: 2026-11-15
- 検証区分: A
- 備考: INP（操作から次の描画まで）が 200 ms 以下を「良い」とする推奨。測定は 75 パーセンタイルが目安と同ページが述べる

### S18 Superhuman

> The 100ms rule states that every digital interaction should be faster than 100ms.

- 媒体・日付: Superhuman Blog「Why Superhuman Mail is built for speed: applying the 100ms rule to email」2022-06-28
- URL: https://blog.superhuman.com/superhuman-is-built-for-speed/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 自社製品の速度方針の説明（自称）。同記事は 100 ms を Gmail の Paul Buchheit の発言とするが、出典は第三者のツイートの引用で、本人の一次発言は確認していない（[unverified-and-limits.md](unverified-and-limits.md) の「未検証・伝聞」）

### S19 Page Laubheimer（NN/g）

> In general, the duration of most animations should be in the range of 100–500 ms, depending on complexity and on how far the element is traveling.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きの長さは 100〜500 ms が一般的。調整は複雑さと移動距離による。NN/g の指針で、実験の閾値ではない

### S20 Page Laubheimer（NN/g）

> Simple feedback animations, such as showing a checkbox or toggle switch, should be roughly 100 ms (0.10 seconds) in total duration.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 単純なフィードバックは約 100 ms

### S21 Page Laubheimer（NN/g）

> When animation involves substantial screen changes, such as when a modal window moves into view, a duration of 200–300 ms can be appropriate.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 大きな画面変化（モーダルの出現など）は 200〜300 ms が妥当

### S22 Page Laubheimer（NN/g）

> At 500ms, animations start to feel like a real drag for users — they become cumbersome and annoying.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 500 ms で重く感じ始める。長すぎる動きの上限の目安

### S23 Page Laubheimer（NN/g）

> animating objects appearing or entering the screen usually need a subtly longer duration than objects disappearing or exiting the screen
> a popup window may take 300ms to appear, but only 200 or 250ms to disappear.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 出現は退場よりわずかに長くする（例: 出現 300 ms・退場 200〜250 ms）

### S24 Page Laubheimer（NN/g）

> Most frequently, you’ll want to use an ease-out animation, that starts quickly but slows down.
> Ease-in and ease-in-out are sometimes used for elements leaving the screen, but that sort of easing curve can feel unresponsive if the initial motion takes a little while to get going.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ease-out を既定にする助言。入場に ease-out・退場に ease-in という使い分けも同記事が述べる

### S25 Page Laubheimer（NN/g）

> keep in mind how frequently users will encounter the animation: the more frequent the animation, the more subtle and shorter you’ll want it to be.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 頻度が高いほど控えめに短く。動きの設計の基本問い（どのくらいの頻度で見るか）の根拠

### S26 Page Laubheimer（NN/g）

> Parallax, carousel-forwarding animations, and scroll jacking can make users with vestibular disorders dizzy or nauseated and trigger migraines.

- 媒体・日付: Nielsen Norman Group「Executing UX Animations: Duration and Motion Characteristics」2020-02-09
- URL: https://www.nngroup.com/articles/animation-duration/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 視差・カルーセルの自動送り・スクロールジャックは前庭障害の利用者にめまいや片頭痛を起こしうる、という NN/g の注意

### S27 Google（Material Web のトークン）

> 'duration-short1': if($exclude-hardcoded-values, null, 50ms), 'duration-short2': if($exclude-hardcoded-values, null, 100ms), 'duration-short3': if($exclude-hardcoded-values, null, 150ms), 'duration-short4': if($exclude-hardcoded-values, null, 200ms)

- 媒体・日付: material-components/material-web の生成ファイル tokens/versions/v0_192/_md-sys-motion.scss（Google Material 3 のデザインシステム v0.192・Platform: Web・Scheme: Dynamic。取得は main ブランチ）
- URL: https://github.com/material-components/material-web/blob/main/tokens/versions/v0_192/_md-sys-motion.scss
- 取得日: 2026-11-15
- 検証区分: A
- 備考: duration の short1〜short4 ＝ 50・100・150・200 ms の各トークン。ファイルは自動生成物で、Material 3 の仕様書の文面ではない。値は 2026-11-15 取得時点の v0.192

### S28 Google（Material Web のトークン）

> 'duration-medium1': if($exclude-hardcoded-values, null, 250ms), 'duration-medium2': if($exclude-hardcoded-values, null, 300ms), 'duration-medium3': if($exclude-hardcoded-values, null, 350ms), 'duration-medium4': if($exclude-hardcoded-values, null, 400ms)

- 媒体・日付: material-components/material-web の生成ファイル tokens/versions/v0_192/_md-sys-motion.scss（Google Material 3 のデザインシステム v0.192・Platform: Web・Scheme: Dynamic。取得は main ブランチ）
- URL: https://github.com/material-components/material-web/blob/main/tokens/versions/v0_192/_md-sys-motion.scss
- 取得日: 2026-11-15
- 検証区分: A
- 備考: medium1〜medium4 ＝ 250・300・350・400 ms。short・medium・long・extra-long の 4 段 × 4 の段階構成

### S29 Google（Material Web のトークン）

> 'easing-emphasized': if($exclude-hardcoded-values, null, cubic-bezier(0.2, 0, 0, 1)), 'easing-emphasized-accelerate': if($exclude-hardcoded-values, null, cubic-bezier(0.3, 0, 0.8, 0.15)), 'easing-emphasized-decelerate': if($exclude-hardcoded-values, null, cubic-bezier(0.05, 0.7, 0.1, 1)),
> 'easing-standard': if($exclude-hardcoded-values, null, cubic-bezier(0.2, 0, 0, 1)), 'easing-standard-accelerate': if($exclude-hardcoded-values, null, cubic-bezier(0.3, 0, 1, 1)), 'easing-standard-decelerate': if($exclude-hardcoded-values, null, cubic-bezier(0, 0, 0, 1))

- 媒体・日付: material-components/material-web の生成ファイル tokens/versions/v0_192/_md-sys-motion.scss（Google Material 3 のデザインシステム v0.192・Platform: Web・Scheme: Dynamic。取得は main ブランチ）
- URL: https://github.com/material-components/material-web/blob/main/tokens/versions/v0_192/_md-sys-motion.scss
- 取得日: 2026-11-15
- 検証区分: A
- 備考: emphasized ＝ cubic-bezier(0.2, 0, 0, 1)、emphasized-decelerate ＝ cubic-bezier(0.05, 0.7, 0.1, 1)。standard 系・legacy 系のトークンも同ファイルにある
