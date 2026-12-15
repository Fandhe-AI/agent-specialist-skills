# デザイン史の時代別の節（Apple の転換点 1984〜2012 年）

> `references/design-history-eras.md` から分けた。読み方と記法は [design-history-eras.md](../design-history-eras.md) の冒頭と `../design-history.md` の「読み方と記法」にある。

## Apple の転換点

各転換点を (a) Apple 自身が述べた理由、(b) 記者・批評家の説明、(c) 本 skill の整理に分ける。(a) の「Apple 自身」は、当時の Apple の文書・発表、または在籍中の役員が公の場で述べたものに限る。当事者の回想（Kare・Esslinger など）は Apple の理由ではないので (b) に置く。Apple が公に述べた理由は、社内の実際の意思決定の理由と同じとは限らない。

### Macintosh と初代 HIG（1984〜1992 年）

- 事実: 初代 Macintosh は 1984-01-24 に登場し、画面は 512×342、RAM は 0.125 MB（Apple サポートの仕様表。後年の文書。S155）。1987 年の HIG は、Apple Desktop Interface の基本原則を 10 項目にまとめた（S156）。目次は Metaphors from the real world、Direct manipulation、See-and-point、Consistency、WYSIWYG、User control、Feedback and dialog、Forgiveness、Perceived stability、Aesthetic integrity（OCR。S156）。1992 年版は Modelessness を原則に加え、原則どうしが衝突する場面を認め、カラー化では色は意味を足すために使うと書いた（OCR。S157）。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S156。1987 年版）: "Most people now using computers don’t have years of experience with several different computer systems. What they do have is years of direct experience with their immediate world."
  - 引用（原文、S157。1992 年版）: "Metaphors in the computer interface suggest a use for something, but that use doesn’t define or limit the implementation of the metaphor."
  - 引用（原文、S157。1992 年版）: "you can’t design in accordance with all of the principles all of the time."
  - 引用（原文、S157。1992 年版の色の章）: "Apple’s goal in adding color to the interface is to enhance meaning, not just to color things to improve aesthetics."
- (b) 記者・批評家の説明: 当時の記者・批評家の記事は取得していない。当事者の回想として、Kare は 16×16 の白黒の点で概念をどう表すかを問題として語った（回想で、Apple の公式見解ではない。S110）。
- (c) 本 skill の整理（推測）: 512×342・白黒・小さなメモリーという制約が、少ない点で一目で読ませる記号の設計を促したと読める。1992 年版の HIG（S157）は、メタファーを実物の再現ではなく期待の手がかりと位置づけ、原則を規則ではなく判断の道具として扱う。

### Snow White（frog design）

- 事実: German Design Council の記事は、Snow White の外観を、白い筐体・細く丸めた縁・等間隔の細い通気孔と書き、Apple IIc に最初に採用されたとする（記者の地の文。R。S159）。採用の年は取得していない。
- (a) Apple 自身が述べた理由: 取得していない。当時の Apple の文書も、Jobs の一次発言も確認できていない。
- (b) 記者・批評家の説明: German Design Council の記事（2024-06-05）は、Jobs は Macintosh に集中しつつ、今後のすべての Apple 製品に統一したデザイン言語を求めたと書く（R。Isaacson の伝記に拠る。記事中の Jobs の台詞は記者の再話で、引用しない。S159）。外部の当事者の回想として、frog design の Esslinger は 2013-10-07 に、デザイン言語は普遍ではなく会社の精神に合うべきだという考えに Jobs が少し居心地悪そうだったと書き、自分は製品群を生む包括的な戦略が要ると主張したと書く（回想で、本人の主張。相手方の確認は無い。Apple の見解ではない。S158）。
- (c) 本 skill の整理（推測）: Snow White は、ソフトの HIG と同時期に、ハードでも製品群をまたいで同じ語彙で語ることを目指したものと読める。Liquid Glass の全プラットフォームへの統一と同じ問題を、ハード側で先に扱っていた。Apple 自身がそう述べた資料は取得していない。

### Mac OS 8 の Platinum と Appearance Manager（1997 年）

- 事実: Apple は 1997-07-22 に Mac OS 8 を発表し、新しい platinum appearance を持つ、1984 年以来最大の Mac OS の更新と呼んだ（S161）。同年の HIG は、Mac OS が複数の見た目を提供し、Toolbox が生成する部品はどの見た目でも一貫して振る舞うと書く（OCR。S160）。
- (a) Apple 自身が述べた理由: 新しい見た目を導入した理由を述べた文書は取得していない。取得できたのは、複数の見た目を許した結果についての HIG の説明である（S160）。
  - 引用（原文、S160。1997 年版 HIG。導入の理由ではなく、複数の見た目を許した結果の説明）: "since the Mac OS now provides for multiple appearances, there is no longer a direct correspondence between the appearance of Mac OS interface elements and their behavior."
- (b) 記者・批評家の説明: 取得していない。Mac OS 8 と Copland の関係も確認していない（`../design-history.md` の末尾の一覧）。
- (c) 本 skill の整理（推測）: 見た目と振る舞いを切り離す決定は、以後の再デザイン（Aqua、iOS 7、Liquid Glass）で、標準部品を使うアプリが自動で新しい見た目になる土台になったと考えられる。Big Sur の開発者向けセッションも、多くの変更が自動で反映されると述べた（S182）。標準部品を使うことが、見た目の刷新に追従する条件である。

### Aqua と brushed metal（2000〜2008 年）

- 事実: Apple は 2000-01-05 に Mac OS X を発表し、Aqua は新しいグラフィックスシステムで可能になったと書く（S162）。brushed metal は、2004-05-27 版の HIG では条件付きで使ってよいとされ（OCR。S166）、2008 年版では、Mac OS X v10.5 以降に brushed metal のウィンドウは無いとされた（OCR。S167）。
- (a) Apple 自身が述べた理由: 親しみやすさについて Apple が述べたのは、アイコンが身近な物に見えること（familiarity）の効果に限る（S164）。光沢・半透明の部品が初心者に触ってよいと伝える、という意図を述べた Apple の文は取得していない。
  - 引用（原文、S162。2000-01-05 の発表。新しい見た目の説明）: "Aqua offers a stunning new visual appearance, with luminous and semi-transparent elements such as buttons, scroll bars and windows, and features fluid animation to enhance the user’s experience."
  - 引用（原文、S164。2000 年の開発者向け文書。アイコンが身近な物に見えることの効果）: "This familiarity helps the application become more approachable and non-threatening to novice users"
  - 引用（原文、S163。Jobs が記者に語った言葉。Fortune 2000-01-24 の Schlender の記事）: "We made the buttons on the screen look so good you'll want to lick them,"
  - 引用（原文、S166。2004 年版 HIG）: "Don’t use the brushed metal look indiscriminately."
  - 引用（原文、S167。2008 年版 HIG）: "Important: In Mac OS X v10.5 and later, there are no brushed metal windows."
  - 2008 年版は廃止の事実と移行の手順を述べるが、廃止の理由は取得した範囲に書かれていない（S167）。
- (b) 記者・批評家の説明: TidBITS（Jeff Carlson、2000-01-17）は、基調講演で Jobs が製品はなめたくなるほど良いと主張したと地の文で書き（R。逐語ではない）、新しい見た目は計算機を初めて使う人には清潔で誘うようだと評した（C。S165）。基調講演での逐語は未確認である。
- (c) 本 skill の整理（推測）: Aqua の光沢・半透明は、新しい合成エンジンの能力を見せる面と、初心者に触ってよいと伝える面の両方を持っていた、という読みは本 skill の推測である。Apple の文は、アイコンの familiarity の効果までしか述べない。Liquid Glass の WWDC25 セッションが Aqua を学びの出発点に挙げる（「Liquid Glass」の節）ことは、素材の質感で操作できる層を示す系譜が続いていることを、Apple 自身が認めたものと読める。brushed metal は、2004 年版は条件付きで許容し（S166）、2008 年版（v10.5 以降）には brushed metal のウィンドウの記述が無い（S167）。廃止の理由を Apple は述べていない。

### iPhone OS（2007 年）

- 事実: Apple は 2007-01-09 に iPhone を、大きなマルチタッチ画面と新しいソフトウェアで、指だけで操作する新しい UI として発表した（S113）。画面は 3.5 インチのワイドスクリーン（S113）。
- (a) Apple 自身が述べた理由: 発表文は新しい UI の内容を述べるもので、採用の理由は述べていない。理由に近い説明は、基調講演の Jobs の発言にある（B。S34）。
  - 引用（原文、S113。2007-01-09 の発表。理由ではなく、発表した内容）: "iPhone introduces an entirely new user interface based on a large multi-touch display and pioneering new software, letting users control iPhone with just their fingers."
  - 基調講演で Jobs は、物理ボタンをなくして大きな画面にすると述べ、スタイラスではなく指を使うと説明した（第三者の書き起こし。B。S34）。
- (b) 記者・批評家の説明: 取得していない。
- (c) 本 skill の整理（推測）: 入力が指に変わった時点で、押せる物・動かせる物を実物らしく描くことが、新しい入力方式の学習を助けると考えられた、と読める。ただし 2010 年版より前の iPhone 向け HIG は取得しておらず（手元で最古は 2010 年版。S168）、この読みを裏付ける Apple の文書は手元に無い。

### 質感表現の頂点（2010 年 HIG〜2012 年）

- 事実: 2010 年の iOS HIG（2010-12-09 の改訂履歴）は、実物らしさを勧め、Notes の革と縫い目を例に挙げた（OCR。S168）。Game Center・Find My Friends が登場した iOS の版は一次確認していない。
- (a) Apple 自身が述べた理由:
  - 引用（原文、S168。2010 年版 HIG）: "Often, the more true to life your application looks and behaves, the easier it is for people to understand how it works and the more they enjoy using it."
  - 引用（原文、S168。同じ文書のメタファーの節）: "The most appropriate metaphors suggest a usage or experience without enforcing the limitations of the real-world object or action on which they’re based."
- (b) 記者・批評家の説明: Fast Company（Austin Carr、2012-09-11）は、匿名の元 UI デザイナーの話として、iCal の革の縫い目は Jobs の専用機の内装の質感に基づくと伝えた（R。匿名の 1 人の証言で、1 本の記事だけの主張。S170）。David Pogue（Scientific American、2013-02-01）は、Find My Friends には物理世界の対応物が無く、革の見た目は奇妙だと評した（C。S172）。Farhad Manjoo（Slate、2012-11-01）は、Forstall の退任を質感表現の責任と結びつける見方を一面的な物語と呼び、退任は Maps の謝罪文への署名を拒んだことに関係すると報じられたと書く（C。S171）。Apple の 2012-10-29 の発表は、Ive が全社の Human Interface を率いること、Forstall が翌年に退社することを述べるだけで、退社の理由も、デザインの方針への言及も無い（A。S169）。報道ではこう語られるが、Apple は理由を述べていない。
- (c) 本 skill の整理（推測）: 2010 年の HIG の、本物らしいほど分かりやすく楽しいという記述（S168）は、比喩を期待の手がかりとした 1987・1992 年の線（S156、S157）から、本物の再現へ寄った記述である。手がかりを越えた再現（Find My Friends の革）は、対応する実物が無いと意味を持たない、というのが批判の要点である。比喩は、実物の操作を知っている人に向けて、操作の手がかりになる範囲で使う。人事と iOS 7 の方針転換の因果は、Apple が述べていないので、報道の範囲にとどめる。
