# designer-creative-coding 出典台帳: 制作会社・個人の制作記録（abeto・Bruno Simon・Lusion・Awwwards）（S73〜S113）

[sources.md](../sources.md) から分けた台帳の一部。S73〜S113 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S73 abeto

> The goal was to make it look rich without killing the performance; to make it feel vibrant even on an old phone.

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 古い端末でも豊かに見える、という性能目標が設計の最初から置かれている

### S74 abeto

> Color atlas: we used a tiny 16x16 pixel texture for every single color in the game. It made it incredibly easy to change the lighting or the mood of the whole world at once.

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: ゲームの色を 16×16 ピクセルの小さなテクスチャ（カラーアトラス）で扱い、世界の照明や雰囲気を一度に変えやすくした。引用は「全色に 1 つの小さなテクスチャ」と読めるが、枚数の数え方は原文から断定しない

### S75 abeto

> To keep the frame rate high, we created a custom LOD (Level of Detail) system. It swaps out high-detail objects for simpler ones as you move away, but it does so while preserving the overall visual shape of objects, so the "popping" effect often seen in games is minimized. 4 levels of LODs, with wireframes to see how polygons change

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 独自の LOD（4 段階）。形を保ちつつ切り替えの「ポップ」を減らす

### S76 abeto

> Safari on iPhone is super picky with its limits, and if you use too much memory, the browser just kills the page without warning. To avoid that, we track every asset and clear it from memory the second it's not needed.

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: iPhone の Safari はメモリ超過でページを警告なしに終了する。資産を使い終えたら即解放する。具体的な MB 上限は記事に無い（数値は別途未検証）

### S77 abeto

> We built the UI directly in WebGL so we could animate every detail without any restrictions.

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md / references/design-history.md
- 備考: UI まで WebGL で描く選択。アクセシビリティ上の代償は記事で触れていない

### S78 abeto

> We also wanted anyone to be able to play, regardless of their setup: Mobile: you can play with one finger.

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 操作の簡単さ（モバイルは指 1 本、デスクトップはマウスだけ）を設計目標にしている。支援技術への対応は記事に無い

### S79 abeto

> To protect that quiet, exploratory feeling, we capped the "virtual rooms" at 10 players per instance

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 部屋の人数を 10 人に制限した。理由は「静けさ」を守るため（性能の理由ではない）

### S80 abeto

> 3D: Houdini & Blender. UI: Figma & Photoshop. Code: Three.js, three-mesh-bvh, vanilla Javascript, and C++.

- 媒体・日付: Awwwards「Messenger」事例記事 2026-01-15（制作 abeto）
- URL: https://www.awwwards.com/messenger.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: 使用技術。3D は Houdini と Blender、UI は Figma と Photoshop

### S81 Communication Arts（abeto への質問への回答）

> The most difficult aspect was undoubtedly carrying out such an ambitious project as a small team of two.

- 媒体・日付: Communication Arts「Messenger」webpicks
- URL: https://www.commarts.com/webpicks/messenger
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 2 人のチームで作った。3D 素材・音を含む作品でも、小さなチームで可能だった例

### S82 abeto（Communication Arts）

> Since it was an internal project, we didn’t have any time constraints other than the ones we set for ourselves.

- 媒体・日付: Communication Arts「Messenger」webpicks
- URL: https://www.commarts.com/webpicks/messenger
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 社内企画で締め切りが自分たちで決めた分しかなかった。受託の制作期間に一般化しない

### S83 Awwwards（年間賞の勝者一覧）

> Developer Site of the Year 54 votes Messenger

- 媒体・日付: awwwards.com/annual-awards/winners（ページに年の記載は無い）
- URL: https://www.awwwards.com/annual-awards/winners
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: Messenger が Developer Site of the Year（54 票）。年は同ページに無いため、本 skill は年を書かない

### S84 Bruno Simon（Awwwards 事例記事）

> To avoid that trap, I set a release goal for the end of 2025.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: クライアントのいない制作の終わらなさを、公開目標で止めた。個人制作の進め方

### S85 Bruno Simon

> It took me a little over a year to finish the project, but I’m genuinely proud of the result.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md / examples/shader-gradient-background.md / references/design-history.md
- 備考: 制作期間は 1 年強（個人）。受賞作級の作り込みに要する時間の目安として使う

### S86 Bruno Simon

> Most of the time, performance is the real constraint on creativity.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 性能が創造性の主な制約、という制作者本人の言葉

### S87 Bruno Simon

> Each blade is made of a single triangle, and there are around 78,400 blades in total, so roughly 78,400 triangles.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / references/design-history.md
- 備考: 草 1 枚を三角形 1 つで作る。約 78,400 枚。手続き的な軽い形状の例

### S88 Bruno Simon

> I relied heavily on instancing for trees, foliage, benches, lanterns, bowling pins, bricks, and more.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: インスタンシングを多用（木・葉・ベンチ・ランタンなど）

### S89 Bruno Simon

> The palette is a texture that contains all the scene’s colors, and each model retrieves its color through UV mapping. This allows color variations across merged geometries without relying on vertex colors.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 色をパレットのテクスチャに集約し、モデルは UV で色を引く

### S90 Bruno Simon

> Textures are kept as small as possible and compressed using GPU-friendly formats like ETC1S and UASTC.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: テクスチャを GPU 向けの圧縮形式で小さくする（KTX2 の ETC1S・UASTC）。モデルは DRACO で圧縮したとも書かれている

### S91 Bruno Simon

> On mobile devices, the experience automatically switches to a lower quality preset: water blur and depth-of-field effects are disabled, and shadow map resolution is reduced.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: モバイルは低品質プリセットへ自動で切り替える（水のぼかし・被写界深度を切り、影の解像度を下げる）

### S92 Bruno Simon

> the experience automatically runs on WebGPU when available, delivering better performance without any additional work.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: TSL により WebGPU が使える環境では自動で WebGPU になる（本人の記述。2025 年時点）

### S93 Bruno Simon

> To preserve the immersive feel of the portfolio, I wanted to avoid traditional HTML UI as much as possible.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md / references/design-history.md
- 備考: HTML の UI を避けて 3D で UI を作る選択。この選択のアクセシビリティ上の代償は記事で触れていない

### S94 Bruno Simon

> recreating standard interactions entirely in 3D, including clicks, scroll, keyboard input, and touch gestures.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: クリック・スクロール・キーボード・タッチを 3D 内で再実装した。標準の挙動を自作するコストの例

### S95 Bruno Simon

> The front-end code is available on GitHub under the MIT license.

- 媒体・日付: Awwwards「Bruno's Portfolio」事例記事（本人執筆）
- URL: https://www.awwwards.com/brunos-portfolio-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: フロントのコードは MIT で公開（再利用の可否は個別のリポジトリで確認）

### S96 abeto（Awwwards 事例記事）

> At this stage, we prefer using grey mockups and sketches to communicate our ideas. The focus here is on mapping out the user journey

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 最初は灰色のモックとスケッチで体験の流れ（ユーザーの旅）を詰める

### S97 abeto

> we create simple “previs” animations. These are quick, untextured renders designed to clarify our ideas and get everyone on the same page before we dive into execution.

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 静止モックで伝わらない部分は、簡単な previs（質感なしのレンダー）で合意を作る

### S98 abeto

> directly in the browser. We have custom tools that make it possible to update changes to shaders, textures, and models in real time.

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: references/design-history.md
- 備考: コードと 3D アートをブラウザ上で同時に進める。シェーダー・テクスチャ・モデルを実時間で更新できる自社ツール

### S99 abeto

> Another advantage of working directly in the browser is that we can continuously measure performance during development, making adjustments as needed to ensure smooth navigation on low-end devices.

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: ブラウザで作るので、開発中から性能を測り、低性能端末で滑らかさを確かめる

### S100 abeto

> After Bureaux supplied us with moodboards to set the tone and style, some of their own renders and 3D assets, and a general outline of the site’s content, we began designing our first concept.

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: ムードボード・レンダー・3D 素材は依頼側から提供された。コード外の素材の工程の例

### S101 abeto

> Procedural approaches need to be chosen carefully, since setting them up can take a significant amount of time.

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/scroll-procedural-3d.md
- 備考: 手続き的な生成は、導入に時間がかかるので慎重に選ぶ。本 skill の「手続き的な形状」の限界の根拠

### S102 abeto

> we developed our own exporter that converts VDB data into a browser-friendly format.

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 体積データを Web 向けに変換する独自の書き出し器。素材の工程が自作ツールを要する例

### S103 abeto

> Implementing UI in WebGL can unlock a range of high-performance effects.

- 媒体・日付: Awwwards「Igloo Inc: Case Study」（制作 abeto、依頼側 Bureaux）
- URL: https://www.awwwards.com/igloo-inc-case-study.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: UI を WebGL で作ると、グリッチや文字の入れ替えなどを軽く実現できるという主張（HTML/CSS との比較は記事内の主張）

### S104 Lusion（Edan Kwan・Paul Catoera）

> At Lusion, we care more about the final experience than any particular tool. The pipeline follows the idea, not the other way around.

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 2 / 7)」2026-04-21 更新（複数著者）
- URL: https://blog.lusion.co/oryzo-bts-part-2-7-3d-design-and-motion-graphics
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 道具より最終体験を優先する、という制作会社の方針

### S105 Lusion

> We tried image sequences and video, but they lacked the interactivity we wanted. We also tested real time PBR rendering, but it did not quite reach the visual quality we were aiming for.

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 2 / 7)」2026-04-21 更新（複数著者）
- URL: https://blog.lusion.co/oryzo-bts-part-2-7-3d-design-and-motion-graphics
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 画像列・動画・リアルタイム PBR を試し、品質と対話性の不足から Gaussian splatting を選んだ

### S106 Lusion

> We pushed it to around 900,000 splats already, but if you look closely at the desk and the cutting mat, you can still see plenty of flaws in the wooden details and the fine sketch lines.

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 2 / 7)」2026-04-21 更新（複数著者）
- URL: https://blog.lusion.co/oryzo-bts-part-2-7-3d-design-and-motion-graphics
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 全体を Gaussian splat にすると、約 90 万でも木目や細い線に欠点が残った

### S107 Lusion

> We used splats only for the props and the desk reflections. Once we narrowed the splat content to the elements that actually benefited from it, the result immediately looked better, even with far fewer points: around 78,233 splats on desktop and 44,683 on mobile

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 2 / 7)」2026-04-21 更新（複数著者）
- URL: https://blog.lusion.co/oryzo-bts-part-2-7-3d-design-and-motion-graphics
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: examples/particle-product-hero.md
- 備考: splat を小物と反射だけに限り、デスクトップ約 78,233・モバイル約 44,683 にした。端末ごとに数を変える例

### S108 Lusion

> a high quality 3D scan of a real hand that we purchased from 3D Scan Store

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 2 / 7)」2026-04-21 更新（複数著者）
- URL: https://blog.lusion.co/oryzo-bts-part-2-7-3d-design-and-motion-graphics
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / references/design-history.md
- 備考: 手の 3D スキャンは購入した素材。コード外の素材の工程の例

### S109 Lusion（Edan Kwan）

> Oryzo is a year long internal project

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 1 / 7)」2026-04-21 更新
- URL: https://blog.lusion.co/oryzo-bts-part-1-7-concept-and-creative-direction
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / references/design-history.md
- 備考: 1 年がかりの社内企画（制作会社自身の記述）

### S110 Lusion

> The goal was not to overwhelm the user. The goal was to make them look at the product, believe the framing, and feel the brand language around it.

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 1 / 7)」2026-04-21 更新
- URL: https://blog.lusion.co/oryzo-bts-part-1-7-concept-and-creative-direction
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md
- 備考: 商品サイトでは派手な動きを抑え、商品を見てもらうことを優先した。制作会社が自作の規範として述べたもの

### S111 Lusion（Edan Kwan・Andrii Ovsiannikov）

> Around 99 percent of the type on the site is set in a single family. The colour system is just four values: a cream, a near black, a muted olive, and an orange.

- 媒体・日付: Lusion ブログ「Oryzo BTS (Part 3 / 7)」2026-04-21 更新
- URL: https://blog.lusion.co/oryzo-bts-part-3-7-website-ux-ui-and-illustrations
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 書体 1 つ・色 4 つに絞る。UI を演出の邪魔にしない選択（見た目の方向性は designer-web の領分）

### S112 Matteo Donini（Awwwards 事例記事）

> We built it as a GPGPU simulation of up to 1.6 million particles.

- 媒体・日付: Awwwards「iyO - Case Study」2026-07-22
- URL: https://www.awwwards.com/iyo-case-study-selling-the-worlds-first-audio-computer.html
- 取得日: 2026-11-15
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / references/design-history.md
- 備考: 最大 160 万粒子の GPGPU シミュレーション。端末の性能予算を超える数でも、設計の意図に合わせて制御している例

### S113 Matteo Donini

> under NDA, they came to us as the device's real CAD, the same engineering files the hardware is built from, each carrying thousands of components and far too heavy for any browser to render in real time. Turning them into something that loads on a phone meant rebuilding each one, retopologizing the geometry down to what actually reads on screen, baking the fine detail into textures instead of carrying it in millions of polygons, and exporting to lean, Draco-compressed glTF.

- 媒体・日付: Awwwards「iyO - Case Study」2026-07-22
- URL: https://www.awwwards.com/iyo-case-study-selling-the-worlds-first-audio-computer.html
- 取得日: 2026-11-16
- 検証区分: A
- 使用箇所: SKILL.md / examples/particle-product-hero.md / references/design-history.md
- 備考: CAD をそのまま Web に出せず、リトポロジー・テクスチャへのベイク・Draco 圧縮の glTF にした。素材の工程がコードの外にある証拠
