# デザイン史の時代別の節（Apple の転換点 2013 年〜・早見表）

> `references/design-history-eras.md` から分けた。読み方と記法は [design-history-eras.md](../design-history-eras.md) の冒頭と `../design-history.md` の「読み方と記法」にある。

## Apple の転換点（続き）

### iOS 7（2013 年）

- 事実: Apple は 2013-06-10 に、iOS 7 を新しい UI で完全に再設計し、既存の利用者にはすぐ馴染むと発表した（S116）。HIG の「Designing for iOS 7」は、Deference・Clarity・Depth の 3 テーマを掲げ、物理性と写実の表現を見直すよう書き、枠なしのボタンを受け入れるよう勧めた（保存コピー。S174）。2013 年版の Deference の文面（S174）は、後年（2018 年）の旧 HIG（S44）の文面と違う。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S116。Ive の発言としてリリースに載ったもの）: "True simplicity is derived from so much more than just the absence of clutter and ornamentation—it’s about bringing order to complexity,"
  - 引用（原文、S173。apple.com の iOS 7 Design ページ。無署名）: "Ultimately, redesigning the way it works led us to redesign the way it looks."
  - 引用（原文、S174。2013 年版 HIG）: "Reconsider visual indicators of physicality and realism. Bezels, gradients, and drop shadows sometimes lead to heavier UI elements that can overpower or compete with the content."
  - 引用（原文、S175。Ive、USA Today 2013-09-19）: "we understood that people had already become comfortable with touching glass, they didn't need physical buttons, they understood the benefits,"
  - 引用（原文、S175。Federighi、同じ記事。過去の影の表現への評価で、導入の理由そのものではない）: "Before, the shadowing effect we used was a great way to distract from the limitations of the display."
  - Apple 自身の説明の要約: 理由として挙げられた観点は、表示性能が上がったこと（Federighi は同じ記事で、iOS 7 を Retina 以後の最初の UI と呼び、GPU の伸びに言及した。括弧内は記者の補足。S175）、利用者がタッチに慣れたこと（Ive。S175）、内容を主役にすること（HIG の Deference。S174）の 3 つに整理できる。
- (b) 記者・批評家の説明: USA Today（Marco della Cava、2013-09-19）は、Jobs の時代に確立した質感表現の型が、Game Center のフェルトとともに退けられたと地の文で書く（R。S176）。批評家の主張として、Norman（2015 年。S12）と Norman・Tognazzini（2015 年。S13）は、Apple のソフトウェアは discoverability・feedback・recovery を失ったと批判し、Tognazzini（2014 年。S14、S35）は、複雑さを隠すことと、見えないコントロールの広がりを批判した。枠なしのボタンの推奨は、押せるものの手がかりを減らしたと読める箇所だが、批判が iOS 7 のどの変更を指すかは特定していない。Forstall の退任と方針転換の因果は、前節のとおり Apple が述べていない。
- (c) 本 skill の整理（推測）: Apple が挙げた 3 つの観点は、いずれも、比喩は学習の足場で、足場が要らなくなれば外す、という考え方で一貫すると読める。足場を外す判断は、利用者の習熟を前提にしている。新しい入力（空間、視線）では足場がまた要る。

### Yosemite と San Francisco（2014〜2015 年）

- 事実: Apple は 2014-06-02 に OS X Yosemite を、iOS と連携するよう設計したと発表した（S177）。2015 年の WWDC15 の Session 804 は、システムフォントの San Francisco と、Apple Watch 用の SF Compact を紹介した（S178）。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S177。2014-06-02 の発表）: "With Yosemite, OS X has been redesigned and refined with a fresh modern look where controls are clearer, smarter and easier to understand, and streamlined toolbars put the focus on your content without compromising functionality."
  - 引用（原文、S178。WWDC15 Session 804）: "San Francisco unifies our platform with a consistent typographic voice and a reading experience."
- (b) 記者・批評家の説明: 取得していない。
- (c) 本 skill の整理（推測）: iOS 7 の方針（内容を主役にする、半透明で文脈を残す）を Mac に移したのが Yosemite で、書体でプラットフォームの声をそろえたのが San Francisco である。統一の手段として、まず書体と素材（半透明）を共有した順序は、Liquid Glass の統一にも通じる。

### SF Symbols（2019 年）

- 事実: 2019 年の WWDC19 の Session 206 で、Apple は iOS 13 でシステムの記号をすべて描き直したと述べた（S179）。記号は、文字と同じ typographic points で指定する（S179）。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S179）: "Symbols are used in a variety of ways, and designing symbols comes with an inherent challenge, which is pairing them nicely with the other essential element of any UI, which is text."
- (b) 記者・批評家の説明: 取得していない。
- (c) 本 skill の整理（推測）: 記号を絵ではなく文字の一部として扱う決定である。Kare の 16×16 の点から、文字と同じ単位で拡大縮小する記号へ移った。アイコンを自作するときは、まず文字と並べて、大きさ・太さ・基準線が合うかを見る。

### Big Sur（2020 年）

- 事実: Apple は 2020-06-22 に macOS Big Sur を、新しいデザインで発表した（S180）。Dock のアイコンは、Apple の製品群のアイコンと一貫するよう設計し直された（S180）。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S180。2020-06-22 の発表）: "The entire experience feels more focused, fresh, and familiar, reducing visual complexity and bringing users’ content front and center."
  - 引用（原文、S181。Federighi、The Independent 2020-11-13）: "They all just feel of a family – there's just less cognitive load to the switching process."
  - 引用（原文、S181。同じインタビュー。タッチ対応の準備とする見方への否定）: "We had designed and evolved the look for macOS in a way that felt most comfortable and natural to us, not remotely considering something about touch."
- (b) 記者・批評家の説明: The Independent の記者（Andrew Griffin）は、大きく間隔の広いボタンは指で触るのに向くと多くの論者が指摘したと書く（R。S181）。
- (c) 本 skill の整理（推測）: Apple が理由として述べたのは、視覚の複雑さを減らすこと、内容を前に出すこと、製品群の間の一貫性である。iOS 7 の Deference と同じ方向である。製品をまたいで見た目をそろえる目的は、切り替えの負荷を下げることで、見た目をそろえること自体ではない。

### visionOS（2023 年）

- 事実: Apple は 2023-06-05 に Vision Pro を発表し（S122）、従来の画面の境界を越える 3 次元の UI を、目・手・声で操作すると書いた。既存の iPhone・iPad のアプリも動く（S122）。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S183。WWDC23 Session 10072）: "With so many new possibilities, strike a balance with what's familiar."
  - 引用（原文、S183。同じセッション）: "The glass material provides contrast with the world, gives people more awareness of their surroundings, and adapts to different lighting conditions."
- (b) 記者・批評家の説明: 取得していない。
- (c) 本 skill の整理（推測）: 第 1 原則が Familiar であることは、新しい入力ではまた足場が要る、という判断と読める（iOS 7 の節の裏返し）。ガラスは、周囲という内容を隠さない素材として選ばれた。Liquid Glass は、この素材を平面の端末へ持ち帰った。

### Liquid Glass（2025〜2026 年）

- 事実: Apple は 2025-06-09 に、新しいデザインを iOS 26・iPadOS 26・macOS Tahoe 26・watchOS 26・tvOS 26 に広げると発表した（S185）。操作部品は、角の丸い現代のハードウェアとウィンドウに合わせて、同心円状に作り直された（S185）。2026-06-08 の WWDC26 で、Liquid Glass の作り方の基盤から調整された（S31。B）。使いどころの規則（ナビゲーションの層に限る、コンテンツ層には使わない）は S30 にある。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S185。2025-06-09 の発表）: "For the very first time, the new design extends across platforms — iOS 26, iPadOS 26, macOS Tahoe 26, watchOS 26, and tvOS 26"
  - 引用（原文、S185。同じ発表の続き）: "to establish even more harmony while maintaining the distinct qualities that make each unique."
  - 引用（原文、S185。同じ発表の副題）: "A universal design across platforms brings more focus to content and a new level of vitality while maintaining the familiarity of Apple’s software"
  - 引用（原文、S184。WWDC25 Session 219）: "It builds on learnings from all the way from the Aqua user interface of Mac OS X, through to the realtime blurs of iOS 7, to the fluidity of iPhone X, the flexibility of the Dynamic Island, and the immersive interface of visionOS."
  - 引用（原文、S184。同じセッション）: "Building off these learnings, rather than trying to simply recreate a material from the physical world, Liquid Glass is a new digital meta-material that dynamically bends and shapes light."
  - 引用（原文、S32。Federighi、TechRadar 2025-06-10）: "Suddenly, the black thing comes in, and you can't read any of your text, or it looks poor."
- (b) 記者・批評家の説明: NN/g（Raluca Budiu、2025-10-10）は、上に重ねたものは見えにくくなるという古い知見を挙げて可読性を批判した（批評家の評価。S15。専門家の評価で、ユーザー調査の結果ではない可能性がある）。WWDC26 の調整の具体（透明度の調整など）は MacRumors の報道による（S31。B）。
- (c) 本 skill の整理（推測）: Apple の発表は、どこでも同じ見た目ではなく、同じ素材と規則での統一を述べていると読める。物理の素材の再現ではないという言い方は、iOS 7 で外した写実に戻ったのではない、と Apple が線を引いたものと読める。ただし、素材の質感で層を示す点は Aqua 以来の系譜で、可読性の問題も同じ系譜にある（Aqua の半透明、iOS 7 の半透明、Liquid Glass）。

### 2026 年の HIG の 8 原則

- 事実: HIG は 2026-06-08 に Design principles を再導入し、Purpose・Agency・Responsibility・Familiarity・Flexibility・Simplicity・Craft・Delight の 8 原則にした（S21、S22）。8 原則の内容と旧原則（Clarity / Deference / Depth）は、`../../SKILL.md` の「現行 HIG の原則（2026-06-08）と旧原則」にあり、ここでは繰り返さない（旧原則は S44）。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S21）: "There’s no one right way to apply these principles. Instead, they’re tools to help you weigh competing priorities and make key decisions on the path to a great design."
- (b) 記者・批評家の説明: 取得していない。
- (c) 本 skill の整理（推測）: 1987 年の 10 原則（Macintosh の節。S156）と 2026 年の 8 原則（S22）を並べると、Metaphors は Familiarity に、Forgiveness と User control は Agency に、Aesthetic integrity は Craft に近い。新しく加わった Responsibility と Delight は、1987 年版に独立した原則としては無い（S156）。この対応は本 skill の整理で、Apple は対応関係を述べていない。

## 転換点の早見表

(a) 層の要旨だけを並べる。Apple が公に述べた理由で、社内の意思決定の理由ではない。右の列は本 skill の整理（推測）で、Apple が述べたものではない。

| 転換点 | Apple が述べた主な理由（要旨） | 直前の制約として読めるもの |
|---|---|---|
| Macintosh・初代 HIG | 利用者は計算機の経験より、身の回りの世界の直接の経験を持つ（S156） | 白黒の小さな画面と少ないメモリー（S155） |
| Platinum（Mac OS 8） | 新しい見た目を導入した理由は取得していない。HIG は、複数の見た目を許した結果、見た目と振る舞いが直接対応しなくなると述べた（S160） | 利用者が選ぶ複数の見た目 |
| Aqua | 新しい見た目として光沢・半透明の部品と流れる動きを挙げた（S162）。アイコンが身近な物に見えることが、初心者に近づきやすい効果を持つと述べた（S164） | 新しいグラフィックスシステム（S162） |
| iPhone OS | 理由は取得していない。発表文は新しい UI の内容を述べるだけで、基調講演の説明は B（S34） | 新しい入力（指） |
| 質感表現（iOS の HIG） | 本物らしいほど分かりやすく楽しい（S168） | 新しい入力と、豊かな画像 |
| iOS 7 | 動き方の再設計が見た目の再設計を導いた（S173）。物理性と写実を見直す（S174）。利用者がタッチに慣れた（S175）。過去の影の表現への Federighi の評価は、理由ではなく注記にとどめる | Retina・GPU の伸びと、利用者の習熟 |
| Yosemite・San Francisco | iOS との連携、内容に集中、書体でプラットフォームの声をそろえる（S177、S178） | iOS 7 の方針を Mac へ |
| SF Symbols | 記号を文字と並べる難しさに応える（S179） | 文字と記号の混在 |
| Big Sur | 視覚の複雑さを減らし、切り替えの負荷を下げる（S180、S181） | 端末の家族の広がり |
| visionOS | 新しさと慣れの釣り合い。ガラスで周囲との対比を取る（S183） | 空間の入力 |
| Liquid Glass | 全プラットフォームでの調和と、内容への集中（S185）。物理素材の再現ではなく、デジタルのメタ素材（S184） | 複数のプラットフォームと、角の丸いハードウェア（S185） |
| HIG の 8 原則 | 原則は優先度を比べる道具（S21） | - |

## 年が食い違う出典

出典どうしで年や数が合わないものは、どちらかに決めず、両側を並べる。本書の扱いも書く。

| 項目 | 一方の出典 | もう一方の出典 | 本書の扱い |
|---|---|---|---|
| Alto の稼働開始 | 1972 年（Star の回顧論文。B。S107） | 1973 年（Microsoft の 2011 年の記事。S115） | 幅で書く |
| フラット化の起点 | 2011 年に Metro と Windows 8 が広めた（NN/g。C。S125） | 2010-03-18 の UI ガイド（S114）。着想は Zune・Media Center にさかのぼる（S115） | 何の起点かで使い分ける |
| Bill の論文の掲載号 | 4 月号（Schuster の書評。C。S90） | 5 月号（Kinross。S89） | 後者に従う |
| NYC 路線図の導入 | 1970 年（RIT。R。S97） | 1970 年に受託、1972 年 8 月に導入（NYC Transit Museum。R。S98） | 受託と導入を分けて書く |
| Univers のバリエーション数 | 21（Frutiger。S95） | 59（Vignelli。S99） | 後年の拡張かは未確認として両方を示す |
| 『Grid Systems in Graphic Design』の版年 | 1981 年の Niggli 版（転載の注記。B。S92） | 1968 年の Niggli 版を掲げる別の資料（取得しておらず、出典の項目は無い。S92） | 転載の注記が示す版年を採る。食い違いは解決していない |
| iOS 7 の 3 テーマの文面 | 2013 年版（S174） | 2018 年版（S44） | 当時の版の文面を根拠にし、後年の旧 HIG の文面と混ぜない |
| Tschichold のバーゼル移住 | 第二次世界大戦中（教材 PDF の導入文。S86） | 1933 年から（本人の講演。B。S88） | 本人の言を採る（B） |
