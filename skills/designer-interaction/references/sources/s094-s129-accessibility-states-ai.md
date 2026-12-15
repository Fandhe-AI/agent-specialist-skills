# designer-interaction 出典台帳: 動きを減らす設定・アクセシビリティ・状態の見せ方・AI の応答（S94〜S129）

[sources.md](../sources.md) から分けた台帳の一部。S94〜S129 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S94 W3C（WCAG 2.2 Understanding）

> For any moving, blinking or scrolling information that (1) starts automatically, (2) lasts more than five seconds, and (3) is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it unless the movement, blinking, or scrolling is part of an activity where it is essential
> Understanding SC 2.2.2 Pause, Stop, Hide (Level A)

- 媒体・日付: W3C WAI「Understanding SC 2.2.2 Pause, Stop, Hide (Level A)」（WCAG 2.2 は 2024-12-12 の W3C 勧告）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2.2.2（レベル A）。自動で始まり 5 秒を超える動き・点滅・スクロールには一時停止・停止・非表示の手段が要る

### S95 W3C（WCAG 2.2 Understanding）

> Motion animation triggered by interaction can be disabled, unless the animation is essential to the functionality or the information being conveyed.
> Understanding SC 2.3.3 Animation from Interactions (Level AAA)

- 媒体・日付: W3C WAI「Understanding SC 2.3.3 Animation from Interactions (Level AAA)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2.3.3（レベル AAA）。操作で起きる動きを無効にできること

### S96 W3C（WCAG 2.2 Understanding）

> if scrolling a page causes elements to move (other than the essential movement associated with scrolling) it can trigger vestibular disorders.
> Understanding SC 2.3.3 Animation from Interactions (Level AAA)

- 媒体・日付: W3C WAI「Understanding SC 2.3.3 Animation from Interactions (Level AAA)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: スクロールで要素が動くと前庭障害を起こしうる

### S97 W3C（WCAG 2.2 Understanding）

> Web pages do not contain anything that flashes more than three times in any one second period, or the flash is below the general flash and red flash thresholds.
> Understanding SC 2.3.1 Three Flashes or Below Threshold (Level A)

- 媒体・日付: W3C WAI「Understanding SC 2.3.1 Three Flashes or Below Threshold (Level A)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2.3.1（レベル A）。1 秒に 3 回を超える点滅を含まない（または閾値を下回る）

### S98 W3C（WCAG 2.2 Understanding）

> All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes
> Understanding SC 2.1.1 Keyboard (Level A)

- 媒体・日付: W3C WAI「Understanding SC 2.1.1 Keyboard (Level A)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2.1.1（レベル A）。すべての機能がキーボードで操作できる（経路に依存する入力は例外）

### S99 W3C（WCAG 2.2 Understanding）

> The size of the target for pointer inputs is at least 24 by 24 CSS pixels
> Understanding SC 2.5.8 Target Size (Minimum) (Level AA)

- 媒体・日付: W3C WAI「Understanding SC 2.5.8 Target Size (Minimum) (Level AA)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2.5.8（レベル AA）。ポインタ操作の対象は 24×24 CSS px 以上（例外あり。引用は基準の冒頭）

### S100 W3C（WCAG 2.2 Understanding）

> status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus.
> Understanding SC 4.1.3 Status Messages (Level AA)

- 媒体・日付: W3C WAI「Understanding SC 4.1.3 Status Messages (Level AA)」
- URL: https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 4.1.3（レベル AA）。ステータスメッセージ（保存した・読み込み中など）を、フォーカス移動なしで支援技術に伝える

### S101 W3C（WAI-ARIA Authoring Practices）

> Maintaining visible focus, predictable focus movement, and distinguishing between keyboard focus and the selected state.

- 媒体・日付: W3C WAI「ARIA Authoring Practices Guide: Developing a Keyboard Interface」
- URL: https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: キーボード操作の基本（可視のフォーカス・予測できる移動・フォーカスと選択の区別）

### S102 freee（アクセシビリティー・ガイドライン）

> 認知障害や注意障害があるユーザーの中には、以下のようなコンテンツが他のコンテンツと一緒に同じページに表示されていると、情報を理解することが難しくなるユーザーがいます。 自動更新される 動きがある 点滅する 自動スクロールする

- 媒体・日付: freee「freeeアクセシビリティー・ガイドライン」参考情報「自動的に変化するコンテンツの問題点」（Ver. 202611.0-RELEASE。CC BY 4.0）
- URL: https://a11y-guidelines.freee.co.jp/explanations/dynamic_content-auto-updated.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 国内の事業会社の公開指針。自動更新・動き・点滅・自動スクロールが理解を妨げる、という WCAG 2.2.2 の趣旨の日本語の説明

### S103 freee（アクセシビリティー・ガイドライン）

> freeeではより厳しい条件を示しているレベルAAAの達成基準を採用しています。

- 媒体・日付: freee「freeeアクセシビリティー・ガイドライン」参考情報「自動的に変化するコンテンツの問題点」（Ver. 202611.0-RELEASE。CC BY 4.0）
- URL: https://a11y-guidelines.freee.co.jp/explanations/dynamic_content-auto-updated.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 閃光については WCAG のレベル A の限定的な条件ではなく、1 秒に 3 回以内というレベル AAA の基準を採用している、という自社の方針（同ページの説明）

### S104 freee（アクセシビリティー・ガイドライン）

> 同じページ上に、自動的に開始し5秒以上継続する、点滅や自動スクロールを伴うコンテンツと、他のコンテンツを一緒に配置しない。そのようなコンテンツを作る場合は、ユーザーが一時停止、停止、または非表示にすることができるようにする。

- 媒体・日付: freee「freeeアクセシビリティー・ガイドライン」カテゴリ「動的コンテンツ」のガイドライン項目（WCAG 2.1 の 2.2.2 に対応）
- URL: https://a11y-guidelines.freee.co.jp/categories/dynamic_content.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 2.2.2 を日本語の運用ルールにした形。ガイドライン項目に「重篤度 [MAJOR]」のチェック項目が付く

### S105 デジタル庁（デザインシステムβ版）

> 色の組み合わせとコントラスト比 フォントサイズ キーボード操作、フォーカスインジケーター リンクやボタン等のターゲットサイズ 操作に対応したインタラクション表現 動きのあるオブジェクトの扱い 大きさの可変や内容量の増減を踏まえた外観構造

- 媒体・日付: デジタル庁デザインシステムβ版「アクセシビリティ」（v2.18.2）
- URL: https://design.digital.go.jp/dads/guidance/accessibility/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: デザインシステムの部品が反映するアクセシビリティの項目の並び（「操作に対応したインタラクション表現」「動きのあるオブジェクトの扱い」を含む）。動きの具体値は同ページに無い

### S106 Samhita Tankala（NN/g）

> If a page takes less than 1 second to load, skeleton screens or spinners aren’t necessary, as they likely won’t make a difference to the users’ experience.

- 媒体・日付: Nielsen Norman Group「Skeleton Screens 101」2023-06-04（最終確認 2026-09-02）
- URL: https://www.nngroup.com/articles/skeleton-screens/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 1 秒未満ならスケルトンもスピナーも不要。出すと画面が点滅して追いつけない感じになりうる（同記事）

### S107 Samhita Tankala（NN/g）

> Spinners or wait animations provide feedback to users that the system is working but don’t give any indication on how long users will have to wait; therefore, they are best used when the page takes 2–10 seconds to load.
> Similarly, skeleton screens should be used with a wait time that’s under 10 seconds. On the other hand, progress bars are strongly recommended for any page that takes longer that 10 seconds to load

- 媒体・日付: Nielsen Norman Group「Skeleton Screens 101」2023-06-04（最終確認 2026-09-02）
- URL: https://www.nngroup.com/articles/skeleton-screens/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: スピナーは 2〜10 秒向け。スケルトンは 10 秒未満向け、進捗バーは 10 秒超（同記事）

### S108 Samhita Tankala（NN/g）

> A frame display is not recommended because, if users are forced to wait for too long, they will assume the page isn’t working

- 媒体・日付: Nielsen Norman Group「Skeleton Screens 101」2023-06-04（最終確認 2026-09-02）
- URL: https://www.nngroup.com/articles/skeleton-screens/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 枠だけのスケルトンは勧めない。中身の骨組みが無いと、利用者は動いていないと考える

### S109 Samhita Tankala（NN/g）

> animations of this sort can potentially be distracting, annoying, or even create accessibility problems for some users.
> Some skeleton screens include animations in the form of a pulsating movement, with the use of gradients or elements fading in and out.
> DoorDash uses a short, animated skeleton screen in the form of a shimmer that moves from left to right.

- 媒体・日付: Nielsen Norman Group「Skeleton Screens 101」2023-06-04（最終確認 2026-09-02）
- URL: https://www.nngroup.com/articles/skeleton-screens/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 脈動・シマーのスケルトンは気を散らし、アクセシビリティの問題にもなりうる

### S110 Kathryn Faulkner・Katherine Olvera（Viget）

> We gave the test to 136 people, and the skeleton screen performed the worst by all metrics.
> Users in the skeleton screen group took longer to complete the task
> guessed that the wait time had been longer than users who saw the loading spinner or a blank screen.
> The quickest way to build the test was to use animated GIFs to simulate each loading animation and put them inside an existing testing framework.

- 媒体・日付: Viget「A Bone to Pick with Skeleton Screens」2017-10-19（Wayback の保存コピーで照合。モバイル向けの簡易テスト）
- URL: https://www.viget.com/articles/a-bone-to-pick-with-skeleton-screens/
- 取得日: 2026-11-15
- 検証区分: C
- 備考: スケルトンが体感を速くするという通説への反証（スピナー・空白画面のほうが短く感じられた）。サンプルは 136 人（スケルトン 39・スピナー 39・空白 58）で、アニメ GIF による模擬。因果の一般化はできない

### S111 Kathryn Faulkner・Katherine Olvera（Viget）

> skeleton screens aren’t a silver bullet for increasing perceived performance and should be used thoughtfully.

- 媒体・日付: Viget「A Bone to Pick with Skeleton Screens」2017-10-19（Wayback の保存コピーで照合。モバイル向けの簡易テスト）
- URL: https://www.viget.com/articles/a-bone-to-pick-with-skeleton-screens/
- 取得日: 2026-11-15
- 検証区分: C
- 備考: Viget 自身の結論。「万能ではない」と控えめに述べている

### S112 Katie Sherwin（NN/g）

> If the result will take more than 10 seconds to appear, you should also show users an estimate of when the computer will be finished.

- 媒体・日付: Nielsen Norman Group「Progress Indicators Make a Slow System Less Insufferable」2014-10-26
- URL: https://www.nngroup.com/articles/progress-indicators/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 10 秒超は完了の見積もりを出す

### S113 MDN

> A good general rule for improving perceived performance is that it is usually better to provide a quick response and regular status updates than make the user wait until an operation fully completes

- 媒体・日付: MDN「Perceived performance」
- URL: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/Perceived_performance
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 待たせる処理は、最後まで黙らず、素早い応答と途中経過を返す

### S114 React

> useOptimistic is a React Hook that lets you optimistically update the UI.

- 媒体・日付: React 公式ドキュメント「useOptimistic」（React 19.3）
- URL: https://react.dev/reference/react/useOptimistic
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 楽観的更新の公式 API。サーバーの確定を待たず UI を先に更新する

### S115 Aza Raskin

> Merely removing warnings doesn’t save our work from peril, but using an “undo” function does.

- 媒体・日付: A List Apart「Never Use a Warning When You Mean Undo」2007-07-21（Aza Raskin）
- URL: https://alistapart.com/article/neveruseawarning/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 確認ダイアログではなく Undo で守る、という主張。習慣化した確認は誤って押されるという論拠つき

### S116 Aza Raskin

> If an interface is to be humane, it must respect habituation.
> In the case of the “Are you sure you want to quit?” dialog, our hands have memorized close-and-click as a single continuous gesture.
> Unfortunately, our habits sometimes make us do the wrong thing: we don’t even have time to realize our mistake until after we’ve made it.

- 媒体・日付: A List Apart「Never Use a Warning When You Mean Undo」2007-07-21（Aza Raskin）
- URL: https://alistapart.com/article/neveruseawarning/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 確認の警告は慣れで素通りされる（habituation）。確認ダイアログの多用を避ける根拠

### S117 Aurora Harley（NN/g）

> Ideally, systems should always keep users informed about what is going on, through appropriate feedback within reasonable time.

- 媒体・日付: Nielsen Norman Group「Visibility of System Status (Usability Heuristic #1)」2018-06-03
- URL: https://www.nngroup.com/articles/visibility-system-status/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ヒューリスティック 1。体感速度と状態表示の最上位の原則

### S118 Alita Kendrick（NN/g）

> Microinteractions are trigger-feedback pairs in which (1) the trigger can be a user action or an alteration in the system’s state; (2) the feedback is a narrowly targeted response to the trigger and is communicated through small, highly contextual (usually visual) changes in the user interface.

- 媒体・日付: Nielsen Norman Group「Microinteractions in User Experience」2018-10-21
- URL: https://www.nngroup.com/articles/microinteractions/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: マイクロインタラクションの NN/g の定義（トリガーとフィードバックの組）。Saffer の枠組み（トリガー・ルール・フィードバック・ループとモード）の全体ではない

### S119 Alita Kendrick（NN/g）

> In 2014, Dan Saffer published the book Microinteractions, which defined this concept and outlined a model for designing microinteractions.

- 媒体・日付: Nielsen Norman Group「Microinteractions in User Experience」2018-10-21
- URL: https://www.nngroup.com/articles/microinteractions/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: NN/g の地の文。Saffer の書籍の刊行年（2014）と、概念を定義し設計モデルを示した、という位置づけの根拠。書籍の本文は未照合

### S120 Georgia Kenderova ほか（NN/g）

> Some chatbots autoscroll users at the end of lengthy responses, forcing users to then scroll back up to read from the beginning. This behavior is particularly overwhelming and disorienting when a chatbot streams its response (i.e., it displays its answer incrementally as it is generated), since the users may have already started reading, and then they have to refind their spot in the answer text.

- 媒体・日付: Nielsen Norman Group「AI Chatbots: 10 Design Guidelines」2026-04-24（Georgia Kenderova・Maria Rosala・Tanner Kohler）
- URL: https://www.nngroup.com/articles/ai-chatbots-design-guidelines/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ストリーミング中の自動スクロールは読み始めた位置を見失わせる。調査の対象は、複数サイトの実在の AI チャットボット

### S121 Georgia Kenderova ほか（NN/g）

> Providing suggested prompts reduces user effort by removing the burden of formulating questions.

- 媒体・日付: Nielsen Norman Group「AI Chatbots: 10 Design Guidelines」2026-04-24（Georgia Kenderova・Maria Rosala・Tanner Kohler）
- URL: https://www.nngroup.com/articles/ai-chatbots-design-guidelines/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 提案プロンプトは入力の負担を減らす。ボタンで出す（テキストでなく）という同記事の助言と対

### S122 Georgia Kenderova ほか（NN/g）

> Turo's chatbot opens with a generic phrase that, in effect, says Ask me anything, setting expectations the bot can't meet

- 媒体・日付: Nielsen Norman Group「AI Chatbots: 10 Design Guidelines」2026-04-24（Georgia Kenderova・Maria Rosala・Tanner Kohler）
- URL: https://www.nngroup.com/articles/ai-chatbots-design-guidelines/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 漠然とした導入文は、できないことへの期待を生む

### S123 Saleema Amershi ほか（Microsoft Research）

> Make clear what the system can do. Help the user understand what the AI system is capable of doing.

- 媒体・日付: Amershi ほか「Guidelines for Human-AI Interaction」CHI 2019（Glasgow, 2019-05-04〜09。取得は著者の 1 人 Eric Horvitz のサイトの PDF 写し）
- URL: https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: AI 設計の 18 指針のうち G1（能力の範囲を示す）。PDF は 2 段組のため、指針の見出しと説明文の位置が離れることがある（本引用は連続した 2 文）

### S124 Saleema Amershi ほか（Microsoft Research）

> Make clear how well the system can do what it can do.

- 媒体・日付: Amershi ほか「Guidelines for Human-AI Interaction」CHI 2019（Glasgow, 2019-05-04〜09。取得は著者の 1 人 Eric Horvitz のサイトの PDF 写し）
- URL: https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: G2（精度の見込みを示す）。見出しの文。説明文は PDF の段組で別の位置にある

### S125 Saleema Amershi ほか（Microsoft Research）

> Make it easy to edit, refine, or recover when the AI system is wrong.

- 媒体・日付: Amershi ほか「Guidelines for Human-AI Interaction」CHI 2019（Glasgow, 2019-05-04〜09。取得は著者の 1 人 Eric Horvitz のサイトの PDF 写し）
- URL: https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: G9「Support efficient correction」の説明文。誤ったときに編集・修正・復旧を容易にする。見出しの語（Support efficient correction.）は本文の別の位置に並ぶ

### S126 Saleema Amershi ほか（Microsoft Research）

> Convey the consequences of user actions.

- 媒体・日付: Amershi ほか「Guidelines for Human-AI Interaction」CHI 2019（Glasgow, 2019-05-04〜09。取得は著者の 1 人 Eric Horvitz のサイトの PDF 写し）
- URL: https://www.microsoft.com/en-us/research/project/guidelines-for-human-ai-interaction/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: G16。利用者の操作が AI の今後の振る舞いに与える影響を示す。見出しの文

### S127 Yaniv Leviathan ほか（Google Research）

> Our evaluations indicate that, when ignoring generation speed, the interfaces from our generative UI implementations are strongly preferred by human raters compared to standard LLM outputs.

- 媒体・日付: Google Research「Generative UI: A rich, custom, visual interactive user experience for any prompt」2025-11-18
- URL: https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 自社実験の結果で、「生成の速さを無視すれば」という条件つき。速度という体感の要素を評価から外している点が、画面設計の観点での留保になる（自称）

### S128 Jeff Sauro（MeasuringU）

> three AI-based chat products with 153 U.S.-based panel participants.

- 媒体・日付: MeasuringU「The User Experience of AI-Based Chat Software (2025)」（2025 年 1〜2 月の回顧的な調査）
- URL: https://measuringu.com/ai-based-chat-software-ux-2025/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 3 つの AI チャット製品の利用者（54・49・50 人）による事後の評価。標本は小さく、同記事も「基準値の把握には十分、中程度の差の検出には妥当」と述べる。操作の感触の個別設計の根拠にはならない

### S129 Google Design

> Through 46 separate research studies with hundreds of designs, and more than 18,000 participants from around the world, we’ve fine tuned a system that’s both beautiful and highly usable.

- 媒体・日付: Google Design「Expressive Design: Google's UX Research」（Material 3 Expressive の調査の自社紹介）
- URL: https://design.google/library/expressive-material-design-google-research
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 自社が示す調査の規模（自称）。同記事は色・形・大きさ・動き・包含を表現的デザインの要素に挙げる。動きの個別の数値は取得した範囲に無い
