# designer-creative-coding 出典台帳: 未検証・伝聞と調査の限界

[sources.md](../sources.md) から分けた台帳の一部。区分 U の一覧と、調査の限界を置く。事実・引用として使わない項目を確かめるときに開く。

## 未検証・伝聞

事実・引用として使わない。流通しているが、出典を確認できなかったもの。

- 「iOS の Safari のメモリ上限は NNN MB（端末ごとに異なる）」という具体値: Messenger の記事はページが警告なしに終了されると述べるが（S76）、MB の値は書かない。他の記事の値は取得していない
- 「WebGL のシーンは draw call を 100 以下に」「三角形は N 万以下に」といった数値の目安: 取得した MDN と three.js の文書は「減らすと効く」とだけ述べ、上限値を示さない
- 「Awwwards の 2026 年上半期 SOTD の 61% が没入型 3D」: 検索結果に出た第二次ブログの数値で、一次の集計を確認していない
- 「Lando Norris のサイトは Three.js と深度マップとシェーダーで作られている」: 取得できた範囲では、Awwwards のタグ（WebGL・GSAP・Webflow）以外は確認できていない。技法を断定しない
- 「Vera Molnár は "I imagined I had a computer" と語った」: 検索結果の要約で見た文で、原文のページは取得していない。Right Click Save と Studio International の引用だけを使う
- Jobs の書簡の公開日（2010-04-29）: 検索結果の要約による。書簡の本文に日付は無い
- p5.js・openFrameworks の開始年: 取得した公式ページには年が書かれていない。本台帳では書かない
- Eric Bailey による Awwwards の Best of 2020 候補の確認（2021 年 1 月、Cargo Creative の記事が紹介）: 検索結果の要約のみ。原記事は取得できなかった
- Cydney Stumpel の「アクセシブルな受賞サイトの作り方」ガイド（girl-code.cydstumpel.nl）: JavaScript 描画で本文を取得できなかった
- 「WebGPU は WebGL より常に速い」: 取得した three.js のマニュアルは、場合によっては WebGLRenderer のほうが速いと述べる（S39）。一般則として書かない
- 「AI が作った見た目（既定値に寄った見た目）に飽きた」という声: 2026-11 時点の流行の話で、本台帳に出典を載せていない。本 skill は、既定値に寄っていないかの点検の手順と理由（見た目が画一になる）だけを、本 skill の整理として書く。具体的な見た目の列挙は、導入されていれば designer-web の台帳を参照する
- 「Awwwards の受賞作は軒並みアクセシビリティが低い」という一般化: 本台帳が区分 A で確認したのは Lacoste の 1 件の採点（S136）だけ。S139 は上位 100 万ホームページの検出率で、受賞作の数値ではない

## 調査の限界

- 区分 A の出典は、取得時点の本文である。Web ページは随時改訂される（特に three.js のマニュアル・MDN・Awwwards の採点・WebGPU の対応状況）。three.js は r187 のタグに固定して取得したが、公開サイト（threejs.org）の表示とは異なりうる
- Awwwards のケーススタディのうち、Messenger・Igloo Inc・Bruno's Portfolio は取得でき、逐語で照合した。Oryzo は Lusion のブログ（Part 1〜3）を取得した。Cartier・Santioni・Lando Norris などの技法の記事は取得していない
- 取得できなかった重要な出典: Codrops（403、Wayback で 1 件のみ）、MIT Press の書籍ページ（403）、Active Theory の Medium（直接は 403、Wayback で 2 件）、apple.com の現行ページ（404、Wayback で代替）、wikis.khronos.org の WebGL Wiki（403、Wayback で代替）、Shadertoy の利用規約（取得できず）、Eric Bailey の原記事、Cydney Stumpel のガイド。FWA・CSSDA は未調査
- 領域の空白（出典が薄い論点）:
  - 支援技術（スクリーンリーダー）が実際に WebGL・canvas のフォールバックをどう扱うかの実測。取得したのは仕様（WHATWG）と、実務者の意見・ライブラリの説明のみ
  - 端末のメモリ・GPU の上限の定量（iOS・Android の具体値）。Device Memory API は標準ではなく、対応が限られる（S67）
  - 性能の定量基準（draw call・三角形・テクスチャの MB）の一次の出典。MDN と three.js は方向だけ
  - 省電力・熱・ファン騒音など、WebGL の常時描画が端末に与える影響の測定
  - 日本語圏の制作会社・賞の工程（取得できた範囲では、技法まで追えた国内作品は 0 件）
  - Flash 期の Web 表現を擁護する一次の論考（本台帳は Nielsen・Jobs の批判と Adobe の終了告知のみ）
  - WebGPU の主要ブラウザでの実際の性能・安定性の第三者測定
  - 生成芸術の系譜のうち、Frieder Nake・Georg Nees・Harold Cohen・Cybernetic Serendipity（1968 年）などは取得していない
- 再照合の結果: S01 から S167 の区分 A の 149 項目は、2026-11-15 に本文を新規に取得し直して照合し、149 項目が一致、0 項目が不一致だった。S06・S22・S114・S118・S119・S121・S139・S143 に足した逐語行と、S44・S113・S176 の引用の伸ばしは、その後に追加した（取得済みの本文との照合で一致を確認した）。S168 以降の区分 A の項目は、取得した本文との照合を行った。取得し直しの再照合の結果は、本台帳には記録していない
- 進め方の出典（S168 以降）は、組織・個人の自己説明に偏る。進め方の有効性を第三者が比較した調査は含めていない。WebGL・クリエイティブコーディングの表現の評価基準を述べた一次資料は取得できていない（制作会社の自己説明に限られる）
- 動きの設計（イージング・時間）と、見た目の方向性（色・書体・レイアウトの様式）の出典は、本台帳に含めない。導入されていれば designer-interaction・designer-web の台帳を参照する
