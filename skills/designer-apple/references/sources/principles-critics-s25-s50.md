# designer-apple 出典台帳（S25〜S50）

> `references/sources.md` から分けた。索引と S 番号の対応は [sources.md](../sources.md) にある。

## 引用の台帳（続き）

### S25 Apple（HIG Gestures）

> If you decide to implement a custom gesture, make sure it’s: Discoverable / Straightforward to perform / Distinct from other gestures / Not the only way to perform an important action in your app or game
> Not the only way to perform an important action in your app or game
> If you’re finding it difficult to use simple language and graphics to describe a gesture, it may mean people will find the gesture difficult to learn and perform.
> Initiate undo (left swipe); initiate redo (right swipe).
> Initiate undo; initiate redo.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: HIG「Gestures」（カスタムジェスチャーの条件と、iOS 標準ジェスチャー表の文言）
- URL: https://developer.apple.com/design/human-interface-guidelines/gestures
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: 1 行目の「 / 」は、原文の箇条書き（Discoverable、Straightforward to perform、Distinct from other gestures、Not the only way…）を区切った表記で、現行 HIG の JSON 版から 2026-11-15 に取得（それ以外の行は 2026-11-14）。最後の 2 行は標準ジェスチャー表の三本指スワイプとシェイクの行。ガイドラインの要求水準と OS 自身の標準ジェスチャーの間にずれがあるという指摘は本 skill の分析

### S26 Apple（HIG Digital Crown / Nearby interactions / Feedback / Writing）

> If you don’t provide visual feedback, people are likely to assume that turning the Digital Crown has no effect in your app.
> When anchoring interactions to the Digital Crown, also be sure to back them up with corresponding touch screen interactions.
> Avoid using a nearby interaction as the only way to perform a task.
> Warn people when they initiate a task that can cause data loss that’s unexpected and irreversible.
> In contrast, don’t warn people when data loss is the expected result of their action.
> Check each word to be sure it needs to be there.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: HIG「Digital Crown」「Nearby interactions」「Feedback」「Writing」
- URL: https://developer.apple.com/design/human-interface-guidelines/digital-crown（ほか nearby-interactions / feedback / writing）
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A

### S27 Apple（WWDC26 Session 250）

> So choosing what to build, is often a matter of deciding what not to include.
> When we say simple, we don't mean minimal.
> Simply put, things that look the same should behave the same.
> The trick to metaphors, is making sure they aren't too literal or abstract.
> You might even find that leaning into one principle, feels like you're compromising on another.
> The way to make a design delightful isn't by adding confetti or tacking on extra flourishes at the end of your process.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: WWDC26 Session 250
- URL: https://developer.apple.com/videos/play/wwdc2026/250/
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A

### S28 Apple（WWDC17 Session 802 “Essential Design Principles”）

> In other words, if your app is complex, it is okay to make the most useful 20 percent of functions easier to find by hiding the other 80 percent.
> Too much feedback is annoying. Too much visibility is distracting. Too much progressive disclosure can make work flows inefficient.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: WWDC17 Session 802（登壇 Mike Stern、Design Evangelism Team マネージャー）
- URL: https://developer.apple.com/videos/play/wwdc2017/802/
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: 同セッションは、ハンバーガーメニューに隠すと使いやすさが下がる旨も述べる

### S29 Apple（WWDC18 Session 803 “Designing Fluid Interfaces”）

> Well, we think it boils down to when the tool feels like an extension of your mind.
> If you introduce any amount of lag, things all of a sudden just kind of fall off a cliff in terms of how they respond to you.
> And, helps with discovery. Because you can discover a new gesture along the path of an existing gesture.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: WWDC18 Session 803
- URL: https://developer.apple.com/videos/play/wwdc2018/803/
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: 調査時の補足整理による: 同セッションの説明は、ホームボタン廃止後（iPhone X）のジェスチャーを縦横の 2 軸の 1 つのジェスチャー空間として設計した話の一部。上の 2 行自体は iPhone X に言及していない

### S30 Apple（WWDC25 Session 219 “Meet Liquid Glass” と HIG Materials）

> You may be tempted to use Liquid Glass everywhere but it is best reserved for the navigation layer that floats above the content of your app.
> making it Liquid Glass would make it compete with other elements and muddy the hierarchy.
> To provide enough legibility for symbols or labels, it needs a dimming layer to darken the underlying content.
> Don’t use Liquid Glass in the content layer.
> Use Liquid Glass effects sparingly.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: WWDC25 Session 219（最後の 2 行は HIG「Materials」）
- URL: https://developer.apple.com/videos/play/wwdc2025/219/
- 取得日: 2026-11-15（WWDC25 219）、2026-11-14（UTC。ローカル暦では 2026-11-15）（HIG Materials）
- 検証区分: A
- 備考: 3 行目は Clear バリアントに限った説明。Regular は "provides legibility regardless of context" と述べられている

### S31 Apple（WWDC26 基調講演、発言者名は取得本文で未確認）

> Now, we’re making some additional refinements, starting with updating the foundations of how Liquid Glass is built.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: WWDC26 基調講演（2026-06-08）、TidBITS の書き起こし
- URL: https://tidbits.com/2026/06/08/wwdc26-keynote-shows-apples-tacit-acknowledgment-of-external-pressures/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: 発言者は特定できていない。変更内容（背景の拡散・透明度スライダー等）は MacRumors 2026-06-10 の報道（https://www.macrumors.com/2026/06/10/how-liquid-glass-is-changing-in-ios-27/、区分 B）

### S32 Craig Federighi

> Suddenly, the black thing comes in, and you can't read any of your text, or it looks poor.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: TechRadar（Lance Ulanoff）, 2025-06-10
- URL: https://www.techradar.com/phones/ios/we-did-all-this-work-with-physical-glass-simulating-as-closely-as-we-could-the-actual-properties-of-glass-for-liquid-glass-says-apples-craig-federighi-then-they-went-further
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 暗い画像がガラスの下に入る問題の認識。Apple の解決策は適応するガラス。解決できたかは意見が分かれる

### S33 Alan Dye・Craig Federighi

> And so one of the things that we really started to focus on is, how can we bring more of that delight into our software experiences?
> I feel like when people see our current design on their first look, they’re like, “Oh, well, did it change that much? That feels very comfortable to me. I understand it.”
> Whether that’s video, photo or an application, how do we get out of the way and allow that to really shine through?
> one of our goals here was we said, “We want this to be very familiar to users, right?”

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: Design Matters with Debbie Millman “Craig Federighi and Alan Dye”, 2025-06-16
- URL: https://designmattersmedia.com/podcast/craig-federighi-and-alan-dye/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: 第三者（番組）の書き起こし経由。自動書き起こし由来の誤記を含みうる（同ページには年の誤記が疑われる箇所がある）。SKILL.md 本体は要旨としてのみ使用

### S34 Steve Jobs

> What we’re going to do is get rid of all these buttons and just make a giant screen.
> Nobody wants a stylus. So let’s not use a stylus.
> We wanted something that you couldn’t do by accident in your pocket.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: iPhone 発表基調講演（Macworld San Francisco）, 2007-01-09、第三者書き起こし
- URL: https://singjupost.com/steve-jobs-iphone-2007-presentation-full-transcript/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Apple 公式の書き起こしではない。SKILL.md 本体は要旨としてのみ使用（物理ボタンをなくして大きな画面にする、スタイラスではなく指、ロック解除はポケット内の誤操作を避ける、の 3 点）

### S35 Bruce Tognazzini

> Not everything should have a default. If there isn’t a predictable winner, consider not offering any default.
> Any attempt to hide complexity will serve to increase it
> Apple apparently thought this was a good idea and started copying Microsoft by adding invisible controls from scroll bars to buttons everywhere.
> It’s just fine to make your showroom products look simple, but, to the extent you want to hide complexity to avoid scaring away buyers, do so in the showroom, not in the home or office of the purchaser now trying to accomplish real work.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: asktog.com “First Principles of Interaction Design (Revised & Expanded)”, 2014-03-05
- URL: https://asktog.com/atc/principles-of-interaction-design/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 既定値・複雑さの隠蔽・不可視のコントロール・売り場と実使用の分離

### S36 Don Norman

> In graphical, screen-based interfaces, all that the designer has available is control over perceived affordances.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: jnd.org “Affordances and Design”（公開年は取得本文に記載なし）
- URL: https://jnd.org/affordances-and-design/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: signifier の Norman 本人の定義の逐語は、2008 年のコラム（S123）で取得した。この項目は perceived affordances の根拠。SKILL.md 本体の signifier の説明は本 skill の言葉

### S37 Nielsen Norman Group（Raluca Budiu）

> It wasn’t the most discoverable pattern, but years of repetition made it second nature.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: NN/g, 2025-10-10
- URL: https://www.nngroup.com/articles/liquid-glass/
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: 旧 iOS の、引き下げて出す検索パターンについて

### S38 Apple 広報（声明）

> We are aware that a small number of users are having issues with their third-generation butterfly keyboard and for that we are sorry.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: MacRumors が転載, 2019-03-27
- URL: https://www.macrumors.com/2019/03/27/apple-apologizes-about-third-gen-keyboard-issues/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: 声明の原文ページは未確認。薄さ優先との因果づけは批判側の解釈

### S39 iFixit（Kyle Wiens、批判側の論評）

> The last seven years of Apple laptop designs have pushed the envelope of thinness, sacrificing upgradeability, serviceability, external ports, and usable keyboards along the way.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: iFixit “Jony Ive's Fragmented Legacy: Unreliable, Unrepairable, Beautiful Gadgets”, 2019-06-28
- URL: https://www.ifixit.com/News/30512/jony-ives-fragmented-legacy-unreliable-unrepairable-beautiful-gadgets
- 取得日: 2026-11-15
- 検証区分: C
- 備考: 論評であり因果は批判側の解釈

### S40 Ian Parker（New Yorker 記者の地の文。Ive の発言ではない）

> Apple’s designers, like their competitors, make machines that are almost disposable
> Made of hard white ABS plastic—the material of Legos, and of thousands of Apple studio models a year

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: The New Yorker “The Shape of Things to Come”, 2015-02-23
- URL: https://www.newyorker.com/magazine/2015/02/23/shape-things-come
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 区分 R は記者・第三者の地の文。Wayback の保存コピーで照合

### S41 Shane Richmond（Telegraph 記者の地の文。Ive の発言ではない）

> The ideas are often so new that frequently they have to design the entire production process that the factories will use to make them.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: The Telegraph（第 1 部）, 2012-05-23
- URL: http://www.telegraph.co.uk/technology/apple/9283486/Jonathan-Ive-interview-Apples-design-genius-is-British-to-the-core.html
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 製造工程まで設計に含めるという記者の説明

### S42 Jony Ive（Dieter Rams の仕事への Foreword）

> Simplicity, of course, is not the absence of complexity. Just removing clutter would result in uncomplicated but meaningless products.
> His products seem inevitable, challenging you to question whether there could possibly be a rational alternative.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: Sophie Lovell『Dieter Rams: As Little Design as Possible』（Phaidon, 2011）の Foreword
- URL: https://archive.org/stream/JonathanIve/Jonathan%20Ive%20on%20Dieter%20Rams_djvu.txt
- 取得日: 2026-11-15
- 検証区分: A
- 備考: archive.org の OCR 全文。OCR 由来の誤記がありうる

### S43 Tim Cook（Apple の声明）

> Steve Lemay has played a key role in the design of every major Apple interface since 1999.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: Apple の声明（Dye 退任・Lemay 後任, 2025-12-03）、MacRumors と Daring Fireball が Bloomberg 経由で引用
- URL: https://www.macrumors.com/2025/12/03/apple-alan-dye-joining-meta/
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Lemay 本人の思考様式を示す一次発言は取得できていない

### S44 Apple（旧 HIG「iOS Themes」、2018 年 8 月末のスナップショット）

> Clarity. Throughout the system, text is legible at every size
> Deference. Fluid motion and a crisp, beautiful interface help people understand and interact with content while never competing with it.
> Depth. Distinct visual layers and realistic motion convey hierarchy, impart vitality, and facilitate understanding.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: 旧 HIG「iOS Themes」（Wayback Machine, Copyright © 2018 Apple Inc.）
- URL: https://web.archive.org/web/20180831235351/https://developer.apple.com/design/human-interface-guidelines/ios/overview/themes/
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: 現行 HIG の原則ではない。取得した現行 HIG の 32 ページに Deference の語は無かった

### S45 Apple（AirPods 発表 2016-09-07 と サポート文書）

> Just open the charging case near your iPhone and with a simple tap, AirPods are immediately set up with all the devices signed into your iCloud account, including your iPad and Mac.
> with the new Apple W1 chip they deliver innovative features including high quality sound, great battery life and automatic setup
> Quick Start occupies both devices, so make sure that your devices have been updated to the latest version of iOS or iPadOS and choose a time when you won't need to use your current device for several minutes.
> Ask the other person to tap Accept on their device.
> If the prompt to set up your new device disappears from your current device, restart both devices.
> Make sure that the person you're sending to is nearby, and that you both have Wi-Fi and Bluetooth turned on.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: Apple Newsroom 2016-09-07（広報文）、Apple サポート Quick Start / AirDrop
- URL: https://www.apple.com/newsroom/2016/09/apple-reinvents-the-wireless-headphones-with-airpods/、https://support.apple.com/en-us/102659、https://support.apple.com/en-us/119857
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: 広報文はマーケティング文書。サポート文書は前提条件と失敗時の手順を示す

### S46 Jony Ive

> We hope that if it is truly simple, and we do a good job, then it will endure.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: Vanity Fair（Lessley Anderson）, 2014-10-09（New Establishment Summit での対談の記事化）
- URL: https://www.vanityfair.com/news/tech/2014/10/jony-ive-lessons-from-steve-jobs
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: Rams の long-lasting との対応に使用。同記事の「16 人のチーム」は記者の地の文で、2015 年の New Yorker（19 人）と食い違うため SKILL.md では使わない

### S47 Jony Ive

> our deliverable just begins with form.
> Then a remarkable thing happens at the time you make the first object, the time that you actually give form and dimension to the idea.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: 1 行目は The New Yorker 2015-02-23、2 行目は The Telegraph（第 2 部）2012-05-23
- URL: https://www.newyorker.com/magazine/2015/02/23/shape-things-come、http://www.telegraph.co.uk/technology/apple/9283706/Jonathan-Ive-simplicity-isnt-simple.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: いずれも Wayback の保存コピーで照合。Ive 本人の発言。SKILL.md 本体では要旨として使用

### S48 Apple（HIG Design principles）

> Design is an ongoing commitment.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: HIG「Design principles」
- URL: https://developer.apple.com/design/human-interface-guidelines/design-principles
- 取得日: 2026-11-14（UTC。ローカル暦では 2026-11-15）
- 検証区分: A
- 備考: Craft の記述

### S49 BusinessWeek 編集部（1998-05-25 号のインタビュー前文。Jobs の発言ではない）

> who returned to the company last July after his ignominious 1985 ouster

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: BusinessWeek, 1998-05-25
- URL: https://web.archive.org/web/2012/http://www.businessweek.com/1998/21/b3579165.htm
- 取得日: 2026-11-15
- 検証区分: R
- 備考: Jobs の 1985 年の追放と 1997 年 7 月の復帰の根拠（SKILL.md の Jobs の見出し）

### S50 Jony Ive

> At the risk of sounding terribly sentimental, I do think one of the things that just compel us is that we have this sense that, in some way, by caring, we're actually serving humanity
> we are here to serve the species.

- 本体掲載: いいえ（要旨として使用）
- 媒体・日付: 1 行目は The New Yorker 2015-02-23、2 行目は Stripe Sessions 2025-05
- URL: https://www.newyorker.com/magazine/2015/02/23/shape-things-come、https://stripe.com/en-es/sessions/2025/a-conversation-with-sir-jony-ive
- 取得日: 2026-11-15
- 検証区分: A
- 備考: care を人類への奉仕に結びつける語り口の根拠。2012 年の確認済み発言（Telegraph）には無いため、SKILL.md は「確認できた範囲では 2015 年と 2025 年」と書く。2 行目は退社後の発言
