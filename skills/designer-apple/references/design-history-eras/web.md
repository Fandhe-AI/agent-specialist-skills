# デザイン史の時代別の節（Web）

> `references/design-history-eras.md` から分けた。読み方と記法は [design-history-eras.md](../design-history-eras.md) の冒頭と `../design-history.md` の「読み方と記法」にある。

## Web

### 文書としての HTML と表組みレイアウト（1990〜1999 年）

- 当時の制約: 最初の Web サーバーは nxoc01.cern.ch（後の info.cern.ch）で、1991-05-17 に CERN の中央マシンで一般公開された（S128）。NCSA の Mosaic は 1993 年に最初のアルファ版が出た（W3C の年表。S128）。Lie と Bos は、文書構造とレイアウトの分離が 1990 年の HTML の当初からの目標で、Mosaic は利用者が変えられるのが一部の色とフォントだけだったと書く（S129）。HTML 3.2（1997-01-14）は、既に広く使われていた表・アプレット・画像の回り込みを加えた（S131）。WaSP は、Netscape と Microsoft の 4.0 ブラウザーがほとんど互換性を持たなかったと回想する（S135）。
- 応答: Siegel は、自分の最大の回避策が透明な 1 ピクセルの GIF で、ページの余白の調整に使うと書いた（1997-02-13 の保存コピー。S132）。表をレイアウトの格子として使うことは、HTML 4.01 が戒める形で行われていた（S133）。
  - 引用（原文、S132）: "HTML is a markup language, not a layout language."
- 副作用と反動: Siegel 自身が、透明な画素が白く出る Netscape の不具合を認めた（S132）。HTML 4.01（1999-12-24）は、表をレイアウトだけのために使うと非視覚メディアの表示で問題が起きうるとして、スタイルシートの使用を求めた（S133）。WCAG 1.0（1999-05-05）は、線形化して意味が通らない表をレイアウトに使わないことと、レイアウトと表現にスタイルシートを使うことを求めた（S136）。
  - 引用（原文、S133）: "Tables should not be used purely as a means to layout document content as this may present problems when rendering to non-visual media."
- 示唆（本 skill の整理）: 見た目を固定したい要求に構造の外側の仕掛けで応えると、読み上げ・小さい画面・別のブラウザーで壊れる。この構図は、画像化した見出し、固定幅のヒーロー、`div` を積んだ偽のボタンなど、今の LP でも形を変えて繰り返される。デザインレビューでは、この見た目は意味のある要素で実現されているかを確かめる。まず見出し・段落・リンクだけで意味が通る文書を書き、見た目はその上に重ねる。

### CSS と Web 標準（1994〜2003 年）

- 当時の制約: 文書にスタイルを付ける手段が無く、ブラウザー間の非互換は大きかった（S129、S135）。
- 応答: Lie は 1994-10-10 に、ページ記述言語に頼らず発行者に見た目の影響力を与えるカスケードするスタイルシートを提案した（S130）。CSS1（1996-12-17）は、作者と読者が HTML 文書に文字・色・余白などの見た目を付ける仕組みで、読者が自分のスタイルシートで利用者側の事情に合わせて調整できることも特徴だった（S134）。CSS に対応した最初の商用ブラウザーは 1996 年 8 月の Internet Explorer 3 で、ボックスモデルの多くは未実装だった（S129）。CSS Zen Garden は、HTML を変えずに外部の CSS だけを差し替えて全く異なるデザインを見せた（確認できた最古の保存コピーは 2003-10-01。S137）。
  - 引用（原文、S137）: "The code remains the same, the only thing that has changed is the external .css file."
- 副作用と反動: WaSP の回想（日付なし）は、ブラウザーの対応が進んだ後も、Web の大半が旧来の表現用のハックに縛られたままで、ブラウザーメーカーはもう問題ではないと書き、問題の所在を作り手側に移した（S135）。
- 示唆（本 skill の整理）: Zen Garden が示したのは、同じ構造に複数の見た目を載せられることで、これは後のダークモード・ユーザー設定メディアクエリ、デザイントークンと同じ発想である。CSS1 が当初から読者のスタイルシートを前提にしていた点は、作り手の見た目が最終形ではないことを示す。ユーザーの文字サイズ・配色の設定で崩れない設計は、標準の出発点からの要請と読める。

### Flash の時代と、その終わり（2000〜2020 年）

- 当時の制約: Web フォントの普及前は、見た目の表現のために文字を画像や Flash に閉じ込める必要があった（Typekit の告知。S141）。Flash の登場年と普及の時期は、一次資料で確認していない。
- 応答と副作用: Nielsen は 2000-10-29 に、Flash は悪いデザインを招きやすく、Web の基本的な操作様式を壊し、サイトの核心の価値に使うべき資源を食うと批判した（C。S138）。Jobs の書簡は、iPhone・iPod・iPad で Flash を許さない理由として、独占的であること、映像、信頼性・セキュリティ・性能、電池、タッチ、サードパーティの開発層を挙げた（Apple の立場の表明。2010 年 4 月。S139）。Adobe は 2017-07-25 に、HTML5・WebGL・WebAssembly などの標準が成熟したとして、2020 年末に Flash Player の更新と配布をやめると発表した（S140）。
  - 引用（原文、S139）: "Flash was designed for PCs using mice, not for touch screens using fingers."
- 因果の注意: Adobe の発表が終了の理由に挙げたのは標準の成熟で、Jobs の書簡との因果は Adobe の文書に書かれていない（S140）。書簡が終わりを早めたかどうかは、確認していない（`../design-history.md` の末尾の一覧）。
- 示唆（本 skill の整理）: Jobs の挙げた理由のうち、タッチにはホバーが無いことと電池は、今の LP でもそのまま効く。ホバーでしか出ない情報、重い動画の自動再生、スクロールを奪う演出は、Flash のイントロと同じ失敗を、プラットフォームを替えて繰り返すことになる。動きと表現は、標準の CSS・HTML の中で、止められる形（WCAG の 2.2.2 と 2.3.3。S72）で実装する。

### Web 2.0 の見た目からフラットへ

- 当時の制約と応答: NN/g は、GUI の初期から擬似 3D が操作の手がかりに使われてきたこと、2007 年の Apple のホームページのナビゲーションが光沢のある立体的なタブだったことを挙げる（C。S125）。同じ記事は、フラットデザインが 2012 年頃に広まり、Apple のホームページは 2013 年頃までその流れに抵抗したと書く（C。S125）。
  - 引用（原文、S116）: "iOS 7 is completely redesigned with subtle motion, an elegant color palette and distinct, functional layers that make it feel more alive."
- 副作用と反動: 手がかりの弱い UI は強い UI より利用者の手間が増えた（NN/g の 2017 年の実験。S126）。詳細は GUI・デジタルの「フラット化」の節にある（S126）。
- 因果の注意: iOS 7 の発表文に flat という語は無い（本文照合。S116）。iOS 7 が Web のフラット化を引き起こしたとする出典は確認していない。NN/g が普及に影響したと挙げるのは Metro と Windows 8 である（C。S125）。
- 示唆（本 skill の整理）: Apple っぽい、を平坦・余白・薄い文字と理解する見方は、この節の出典からは支持されない。iOS 7 の発表文が強調したのは、動き・配色・機能的なレイヤーである。装飾を減らすことと、押せるものが押せると分かることは別の問題で、LP ではボタン・リンクの手がかり（形・色・下線・状態変化）を残したまま装飾だけを減らす。

### モバイル化（2009〜2018 年）

- 当時の制約: Luke Wroblewski は 2009-11-03 に、320×480 ピクセルの画面には不要な要素を置く余地が無いと書いた（S142）。Marcotte（2010-05-25）は、ウィンドウ幅・解像度・ユーザー設定・インストール済みフォントなど、作り手が制御できない要素の多さを挙げた（S143）。
  - 引用（原文、S142）: "There simply isn't room in a 320 by 480 pixel screen for extraneous, unnecessary elements."
- 応答: Wroblewski の Mobile First は、モバイルから先に設計することを勧め、理由にモバイルが優先順位付けを強いることを挙げた（S142）。Marcotte の Responsive Web Design は、機器ごとに別のデザインを作るのではなく、同じ体験の側面として扱うことを提案し、技術的な要素を fluid grids・flexible images・media queries とした（S143）。
  - 引用（原文、S143）: "Rather than tailoring disconnected designs to each of an ever-increasing number of web devices, we can treat them as facets of the same experience."
- 副作用と反動: Marcotte 自身が、特定の機器向けの別サイトに事業上の理由がありうると留保した（S143）。NN/g（2018-04-15）は、2010 年以降に余白の多い長いページが増えたと書き、それでも閲覧時間の約 57% はファーストビューに費やされたと報告した（C。S144）。
- 示唆（本 skill の整理）: 狭い画面は優先順位を強いる。LP の構成は、320 px 幅の 1 画面目に残すもの（何の製品か・誰のためか・次の行動）を先に決め、広い画面ではそれを広げる順で考える。WCAG 2.2 の 1.4.10 Reflow（横幅 320 CSS px。S72）とも一致する。長いスクロールの LP でも注意は上部に偏るので、1 画面目だけで要点が伝わるようにする。

### Web フォントとレイアウトの道具（1998〜2023 年）

- 当時の制約: Google は 2010-05-19 に、Web は文字表現で印刷や他の電子媒体より遅れ、文字を画像に焼き込む回避策に頼ってきたと書いた（S146）。Typekit は 2009-05-27 に、ほとんどのフォントは著作権で保護され、CSS でのリンクや Web での再配布を許すものはごく少ないと指摘した（S141）。グリッドレイアウトは、表・float・inline-block・flexbox などで作られてきたが、どれも複雑なグリッドの定義では問題があった（WebKit、2017-03-09。S148）。
  - 引用（原文、S141）: "No longer will you need to trap your content in images or Flash just to express yourself visually."
- 応答: `@font-face` は CSS2（1998-05-12）に含まれ、CSS 2.1（2011-06-07）で削除された（S145）。WOFF 1.0 は 2012-12-13 に W3C Recommendation になり、MDN は `@font-face` を 2015 年 7 月以降、主要ブラウザーで利用可能と表示する（S147）。CSS Grid は Firefox 52（2017-03-07）が対応し、2 次元のレイアウト方式と説明された（S148）。container queries は 2023-02-14 に、すべてのモダンブラウザーの安定版に入った（S149）。
  - 引用（原文、S149）: "Container queries are an alternative to media queries, which apply styles to elements based on viewport size or other device characteristics."
- 副作用と反動: 出典が述べている副作用は、Web フォントの著作権・再配布の問題（Typekit）だけである（S141）。読み込みの遅れや表示のちらつきは、一次資料を取得していない。SF のフォントファイルを Web に配信することは、ライセンス文面からは許諾されていると読めない（S76）。
- 示唆（本 skill の整理）: 文字を画像にする理由は、Web フォントでほぼ無くなった。見出しを画像にせず実テキストで組む（Typekit も、ページはより使いやすく、アクセシブルで、検索可能になると書いた。S141）。表と spacer GIF で作っていた格子は、今は Grid で直接書ける。部品はページの幅ではなく、置かれた場所の幅で振る舞いを変えられる。

### アクセシビリティ・性能・LP の文法（2008〜2026 年）

- 当時の制約: 表レイアウト・spacer・画像化した文字は、非視覚メディアや支援技術で問題を起こした（S133、S136）。体験の質を測る共通の指標が当時どう欠けていたかは、一次資料で確認していない。
- 応答: WCAG 2.0 は 2008-12-11 に、達成基準を特定の技術に依存しない検証可能な文として書いた（S150）。WCAG 2.2 は 2023-10-05 に公開され、2024-12-12 に更新された（S150）。`prefers-reduced-motion` と `prefers-color-scheme` は 2020 年 1 月以降、`prefers-contrast` は 2022 年 5 月以降、主要ブラウザーで使える（S73）。Google は 2020-05-04 に Web Vitals を始め、良い体験の目安は LCP 2.5 秒以内・INP 200 ミリ秒以下・CLS 0.1 以下とされる（S151）。
  - 引用（原文、S151）: "Web Vitals is an initiative by Google to provide unified guidance for quality signals that are essential to delivering a great user experience on the web."
- LP の文法: CSS-Tricks（2020-05-22）は、Apple は製品ページの洗練された動きで知られ、多くは HTML と CSS だけでなく canvas で作られていると書く（第三者の解説。C。S153）。MDN は `animation-timeline` を、スクロールや要素の表示の進行に連動させるプロパティと説明し、2026 年 10 月以降に最新のブラウザーで動作する Baseline の Newly available と表示する（S154）。
  - 引用（原文、S154）: "Since October 2026, this feature works across the latest devices and browser versions."
- 副作用と反動: 出典が述べている副作用は、NN/g の、長いページでも注意は上部に偏るという報告だけである（C。S144）。Apple の製品ページの手法が業界の LP に広まったことと、その副作用（重さ・酔い・操作の奪取）を述べた調査は確認できなかった。
- 示唆（本 skill の整理）: スクロールで語る構成を真似るときは、次の 3 点を条件にする。(1) 1 画面目だけで要点が伝わる。(2) 動きを減らす設定で静止画の構成に置き換わる（S73、S72）。(3) 連番画像のような重い手法が LCP を悪化させない。`animation-timeline` は 2026 年 10 月以降に Newly available になったばかりなので（S154）、古いブラウザーでは動かない可能性がある。動きが無くても内容が伝わる構成を基本にし、動きは上乗せにする。1 画面目に置く大きな画像・動画は LCP の対象になりやすく、サイズ未指定の画像や後から差し込むバナーは CLS を悪化させうる。
