# designer-interaction 出典台帳: 実務者の記事・実装指針（Emil Kowalski・Rauno Freiberg・Jakub Krehel・Vercel・Superhuman・Raycast）（S30〜S61）

[sources.md](../sources.md) から分けた台帳の一部。S30〜S61 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S30 Emil Kowalski

> Before you start animating, ask yourself: what’s the purpose of this animation?

- 媒体・日付: Emil Kowalski「You Don't Need Animations」（emilkowal.ski。ページに日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://emilkowal.ski/ui/you-dont-need-animations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きの前に目的を問う、という個人の立場。実験結果ではない

### S31 Emil Kowalski

> How often users will see an animation is a key factor in deciding whether to animate or not.

- 媒体・日付: Emil Kowalski「You Don't Need Animations」（emilkowal.ski。ページに日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://emilkowal.ski/ui/you-dont-need-animations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きの有無を決める要因は見る頻度、という立場

### S32 Emil Kowalski

> I use Raycast hundreds of times a day. If it animated every time I opened it, it would be very annoying. But there’s no animation at all. That’s the optimal experience.

- 媒体・日付: Emil Kowalski「You Don't Need Animations」（emilkowal.ski。ページに日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://emilkowal.ski/ui/you-dont-need-animations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1 日に何百回も開く道具は動かさないのが最適、という個人の経験。Raycast 側の設計意図を示す発言ではない

### S33 Emil Kowalski

> The same goes for keyboard-initiated actions. These actions may be repeated hundreds of times a day, an animation would make them feel slow, delayed, and disconnected from the user’s actions. You should never animate them.

- 媒体・日付: Emil Kowalski「You Don't Need Animations」（emilkowal.ski。ページに日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://emilkowal.ski/ui/you-dont-need-animations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: キーボード起点の操作は動かさない、という強い個人の主張（"never"）。Apple の HIG は頻度の高い操作の動きを避けるにとどまる（S67）。断定を再生産しない

### S34 Emil Kowalski

> As a rule of thumb, UI animations should generally stay under 300ms.

- 媒体・日付: Emil Kowalski「You Don't Need Animations」（emilkowal.ski。ページに日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://emilkowal.ski/ui/you-dont-need-animations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 個人の経験則（rule of thumb）。NN/g の 100〜500 ms（S19）と併記して使う

### S35 Emil Kowalski

> A scale of 0.97 on the :active pseudo-class should do the job

- 媒体・日付: Emil Kowalski「7 Practical Animation Tips」（emilkowal.ski。日付の記載なし）
- URL: https://emilkowal.ski/ui/7-practical-animation-tips
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 押下で 0.97 に縮める、という個人の値。「0.97」は一例で、検証された最適値ではない

### S36 Emil Kowalski

> Try animating from a higher initial scale instead (0.9+).

- 媒体・日付: Emil Kowalski「7 Practical Animation Tips」（emilkowal.ski。日付の記載なし）
- URL: https://emilkowal.ski/ui/7-practical-animation-tips
- 取得日: 2026-11-15
- 検証区分: A
- 備考: scale(0) から出さず 0.9 以上から出す、という個人の経験則

### S37 Emil Kowalski

> Once a tooltip is open, hovering over other tooltips should open them with no delay and no animation.

- 媒体・日付: Emil Kowalski「7 Practical Animation Tips」（emilkowal.ski。日付の記載なし）
- URL: https://emilkowal.ski/ui/7-practical-animation-tips
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 最初のツールチップだけ遅延し、続く隣は遅延も動きもなし。Vercel のガイドラインにも同趣旨（S52）

### S38 Emil Kowalski

> If you are animating something that is entering or exiting the screen, use ease-out.

- 媒体・日付: Emil Kowalski「7 Practical Animation Tips」（emilkowal.ski。日付の記載なし）
- URL: https://emilkowal.ski/ui/7-practical-animation-tips
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 入退場とも ease-out という個人の主張。NN/g は退場に ease-in も使うと述べる（S24）。両者は食い違う

### S39 Paul Graham（Emil の記事が引用）

> All those unseen details combine to produce something that’s just stunning, like a thousand barely audible voices all singing in tune.

- 媒体・日付: Emil Kowalski「7 Practical Animation Tips」（emilkowal.ski。日付の記載なし）（Emil が Hackers and Painters の引用として載せたもの）
- URL: https://emilkowal.ski/ui/7-practical-animation-tips
- 取得日: 2026-11-15
- 検証区分: B
- 備考: Paul Graham の文を Emil が引用したもの（書籍の原文は照合していない）。細部の積み重ねを主張する論拠の「飾り」として使われている

### S40 Rauno Freiberg

> Interaction design is an artform to make experiences that fluidly respond to human intent.

- 媒体・日付: Rauno Freiberg「Invisible Details of Interaction Design」（rauno.me。2023 年 7 月）。個人の随筆（自称）
- URL: https://rauno.me/craft/interaction-design
- 取得日: 2026-11-15
- 検証区分: A
- 備考: インタラクションデザインの定義の一例（個人の見方）

### S41 Rauno Freiberg

> This essay is not a tutorial nor a collection of guidelines.

- 媒体・日付: Rauno Freiberg「Invisible Details of Interaction Design」（rauno.me。2023 年 7 月）。個人の随筆（自称）
- URL: https://rauno.me/craft/interaction-design
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 著者自身が、この随筆を指針集ではなく観察と位置づけている。指針として引用しない根拠

### S42 Rauno Freiberg

> Great interactions are modeled after properties from the real world, like interruptability.

- 媒体・日付: Rauno Freiberg「Invisible Details of Interaction Design」（rauno.me。2023 年 7 月）。個人の随筆（自称）
- URL: https://rauno.me/craft/interaction-design
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 現実の性質（途中で止められること等）を模す、という立場

### S43 Jakub Krehel

> Transitions interpolate toward the latest state and can be interrupted, while keyframe animations run on a fixed timeline and don’t retarget after they start.

- 媒体・日付: Jakub Krehel「Details that make interfaces feel better」（jakub.kr。日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://jakub.kr/writing/details-that-make-interfaces-feel-better
- 取得日: 2026-11-15
- 検証区分: A
- 備考: CSS transition は最新の状態へ補間して中断できる、keyframe は固定のタイムラインで途中で向きを変えない、という技術的説明

### S44 Jakub Krehel

> CSS transitions are great for interactions, while keyframe animations are better for staged sequences that run once.

- 媒体・日付: Jakub Krehel「Details that make interfaces feel better」（jakub.kr。日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://jakub.kr/writing/details-that-make-interfaces-feel-better
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 操作には transition、一度だけの段階的な演出には keyframe、という個人の経験則

### S45 Jakub Krehel

> If animations aren’t interruptible, it can make the interface feel broken.

- 媒体・日付: Jakub Krehel「Details that make interfaces feel better」（jakub.kr。日付の記載なし）。個人ブログ（自称・経験則）
- URL: https://jakub.kr/writing/details-that-make-interfaces-feel-better
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 中断できない動きは壊れて感じる、という個人の主張

### S46 Vercel（Web Interface Guidelines）

> Honor prefers-reduced-motion. Provide a reduced-motion variant.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きを減らす設定を尊重し、縮小版を用意する

### S47 Vercel（Web Interface Guidelines）

> Necessity check. Only animate when it clarifies cause & effect or when it adds deliberate delight

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動かすのは因果を明らかにするか、意図した楽しさを足すときだけ

### S48 Vercel（Web Interface Guidelines）

> Interruptible. Animations are cancelable by user input.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 動きは利用者の入力で中断できる

### S49 Vercel（Web Interface Guidelines）

> Minimum loading-state duration. If you show a spinner/skeleton, add a short show-delay (~150–300 ms) & a minimum visible time (~300–500 ms) to avoid flicker on fast responses.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 読み込み表示の出し始めの遅延（約 150〜300 ms）と最短の表示時間（約 300〜500 ms）。「~」の付いた目安で、実験の値ではない

### S50 Vercel（Web Interface Guidelines）

> Optimistic updates. Update the UI immediately when success is likely; reconcile on server response. On failure, show an error & roll back or provide Undo.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 楽観的更新の方針。失敗時は誤りを示して巻き戻すか Undo を出す

### S51 Vercel（Web Interface Guidelines）

> Confirm destructive actions. Require confirmation or provide Undo with a safe window.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 破壊的な操作は確認か、猶予つきの Undo

### S52 Vercel（Web Interface Guidelines）

> Tooltip timing. Delay the first tooltip in a group; subsequent peers have no delay.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 最初のツールチップだけ遅延し、同じ群の続きは遅延なし

### S53 Vercel（Web Interface Guidelines）

> Keyboard works everywhere. All flows are keyboard-operable & follow the WAI-ARIA Authoring Patterns.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: すべての流れをキーボードで操作でき、WAI-ARIA のパターンに従う

### S54 Vercel（Web Interface Guidelines）

> Gestures have alternatives. Every drag, swipe, pinch, or path-based action also works with a tap/click control & keyboard unless the gesture is essential.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ジェスチャーに代替の操作を用意する

### S55 Vercel（Web Interface Guidelines）

> All states designed. Empty, sparse, dense, & error states.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 空・疎・密・エラーのすべての状態を設計する

### S56 Vercel（Web Interface Guidelines）

> Stable skeletons. Skeletons mirror final content exactly to avoid layout shift.

- 媒体・日付: Vercel「Web Interface Guidelines」（vercel.com/design/guidelines。改訂日の記載なし。自社の指針で、Web の標準ではない）
- URL: https://vercel.com/design/guidelines
- 取得日: 2026-11-15
- 検証区分: A
- 備考: スケルトンは最終の内容と同じ形にして、レイアウトのずれを避ける

### S57 Vercel（Design Engineering）

> Prototyping design explorations that are easier to do outside of Figma—for example, animations, keyboard controls, and touch are better implemented in code to save the time and effort of reimplementing them from a different medium to the web.

- 媒体・日付: Vercel「Design Engineering at Vercel: What we do and how we do it」2024-03-29（Glenn Hitchcock ほか 5 名の署名）
- URL: https://vercel.com/blog/design-engineering-at-vercel
- 取得日: 2026-11-15
- 検証区分: A
- 備考: アニメーション・キーボード操作・タッチはコードで試すほうがよい、という自社の立場。デザインエンジニアという職能の自己定義の根拠（自称）

### S58 Superhuman

> Cmd+K brings up Superhuman Command, where you can instantly do any action — and also learn the shortcut for next time.

- 媒体・日付: Superhuman Blog「How to build a remarkable command palette」2021-10-12（Tim Boucher）
- URL: https://blog.superhuman.com/how-to-build-a-remarkable-command-palette/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: コマンドパレットで操作を探すと、次回のためにショートカットも学べる、という自社製品の説明（自称）

### S59 Superhuman

> With a command palette, keyboard shortcuts are easy to discover and explore.

- 媒体・日付: Superhuman Blog「How to build a remarkable command palette」2021-10-12（Tim Boucher）
- URL: https://blog.superhuman.com/how-to-build-a-remarkable-command-palette/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: パレットがショートカットの発見を助ける、という主張（自称）

### S60 Raycast

> At the end of the day, people enjoy Raycast because of how it feels, not because of what's under the hood.

- 媒体・日付: Raycast Blog「A Technical Deep Dive Into the New Raycast」2026-05-14
- URL: https://www.raycast.com/blog/a-technical-deep-dive-into-the-new-raycast
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 自社の再構築を説明する記事。「感触」を製品の価値とする自称。技術の詳細は記事本文にあるが、台帳は上の 1 文だけ引く

### S61 Dennis Brotzky（performance.dev）

> A traditional CRUD app doing the same thing takes about 300ms.

- 媒体・日付: performance.dev「How's Linear so fast? A technical breakdown」（第三者の分析。本文に「Linear で働いたことも、コードを見たこともない」と断る）
- URL: https://performance.dev/how-is-linear-so-fast-a-technical-breakdown
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 第三者の推測による説明。Linear の公式発言ではない。数値（数 ms・約 300 ms）は筆者の見積もりで、検証していない
