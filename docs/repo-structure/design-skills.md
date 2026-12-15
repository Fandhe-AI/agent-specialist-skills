# リポジトリ構成の詳細（skills/ 前半: init-claude-specialist と designer-*）

`CLAUDE.md` の Repository Structure から移したツリーの原文。要約は CLAUDE.md、続きは [engineer-editorial-pm-skills.md](./engineer-editorial-pm-skills.md) と [dotclaude-tree.md](./dotclaude-tree.md)。

> 出典台帳などの読み方: 各スペシャリスト skill の `references/sources.md` は索引（S 番号の範囲 → ファイルの表）、台帳の本文は `references/sources/<主題>.md`。`design-history.md` は要点で、大きい時代別は `design-history-eras.md`（さらに大きければ同名ディレクトリ）。examples/ の大きい例は、コード断片・点検・仕様を同階層の別ファイルへ分ける。下のツリーは移設時点の原文で、`sources.md`・`design-history*.md` の説明は分割前のまま、分割先のファイル名は載せない。実際の構成は各スキルの `references/` と `examples/` を確認する。

```
skills/                               -- スキル本体（各ディレクトリに SKILL.md）
  init-claude-specialist/             -- スペシャリスト skill の 1 agent 1 skill セットアップ
    SKILL.md
    sample/                           -- agent/委譲 rule の雛形テンプレートと skill 著作見本
      specialist-agent-template.md    -- .claude/agents/specialists/<name>.md の雛形
      specialist-delegation-template.md -- .claude/rules/specialist-delegation.md の雛形
      specialist-skill-example.md     -- スペシャリスト skill 著作の見本（game-producer 例）
  designer-apple/                     -- Apple 流プロダクトデザイン相談役（スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      design-history-eras.md          -- デザイン史の時代別の詳細（紙・GUI・Web・Apple の転換点と理由）
      techniques-principles-guidelines.md -- 「説明不要」の手法・削り方とデフォルト・HIG の原則・「Apple 風」の混同・制作時の指針
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・Rams との関係・失敗パターン
      review-routing-history.md       -- 他のスペシャリスト skill との分担・デザイン史の使い方・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（LP・スライド・アプリ画面・ダッシュボード・ハードウェア UI・アニメーション・アンチ例。9 件）
  designer-typography/                -- タイポグラファー・エディトリアルデザイナー（文字組・紙面設計。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      composition-rules.md            -- 和文組版の規則（欧文との違い・基本・数値基準・Web の本文組版の対応状況）
      typeface-hierarchy-production.md -- 書体選び・階層とグリッド・「〜っぽく」の翻訳・媒体別の制作時の指針
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・失敗パターン
      review-routing-history.md       -- デザイン史の使い方・他の skill との分担・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（技術スライド・A4 報告書・イベントポスター・長文記事・二言語マニュアル・特大見出しと subgrid の特集ページ。6 件）
  designer-brand/                     -- ブランドデザイナー・アートディレクター（ロゴ・CI・ブランドガイドライン。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      logo-identity-guidelines.md     -- ロゴ・CI の進め方・評価軸・固定と可変・ガイドライン・刷新・小サイズ・制作時の指針
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・ブランドの失敗パターン・「〜っぽく」の翻訳
      review-routing-history.md       -- デザイン史の使い方・他の skill との分担・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（ガイドライン小冊子・イベントの視覚識別・小店の刷新・小サイズと単色・スタートアップのロゴ・ロゴのダークモード。6 件）
  designer-ux-research/               -- UX リサーチャー（ユーザビリティ検証・情報設計。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      methods-numbers.md              -- 手法の選び方・数値基準・NN/g の 10 項目・領域別の制作時の指針
      research-practice.md            -- 情報設計・倫理と同意・ペルソナ・AI 機能の評価観点・結果の共有
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・失敗パターン
      review-routing-history.md       -- デザイン史の使い方・他の skill との分担・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（ヒューリスティック評価・情報設計の見直し・インタビューガイド・結果共有資料・テスト計画書。5 件）
  designer-industrial/                -- インダストリアルデザイナー（物理製品の形・素材・量産・修理。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      form-from-constraints-numbers.md -- 「制約から形へ」の手法・数値基準・EU の修理・循環規制・制作時の指針
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・失敗パターン・「〜っぽく」の翻訳
      review-routing-history.md       -- 他の skill との分担・デザイン史の使い方・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（電気ケトル・介護用検温器・オフィスチェア・携帯スピーカー・コードレス掃除機。指定書・検討書・設計メモ。5 件）
  designer-material/                  -- デザインシステム設計者（Material Design・トークン・コンポーネント仕様・ガバナンス。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      material3-android-web.md        -- Material 3 の構造・Android・Web・Expressive の研究の読み方・制作時の指針
      design-system-practice.md       -- デザインシステムの設計・トークン・ガバナンス・移行
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・失敗パターン・「〜っぽく」の翻訳
      review-process-routing.md       -- 作る前の方向性・デザイン史の使い方・他の skill との分担・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（Android の list-detail 画面・Button の仕様書・ダークテーマ方針・移行計画・デザイントークン・DESIGN.md と DTCG の対応。6 件）
  designer-dataviz/                   -- データビジュアライゼーションデザイナー（統計グラフ・図表・ダッシュボードの図。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      chart-selection-and-encoding.md -- 図の選び方・軸と二軸と円・色・注記・地図・不確実性・Tufte 流と反論・制作時の指針
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・失敗パターン・「〜っぽく」の翻訳
      review-routing-history.md       -- デザイン史の使い方・他の skill との分担・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（需要予測の不確実性帯・sparkline の一覧表・率のコロプレス・二軸の指数化・構成比の棒・図のダーク配色。6 件）
  designer-web/                       -- Web デザイナー（Web の見た目の方向性・傾向・画像と質感・構図。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      trends.md                       -- 傾向の台帳（構成要素・作り方・出典・時点・批判）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      composition-trends-ai-look.md   -- 構図・色・書体・画像と質感の決め方・傾向の読み方・AI が作りがちな見た目の扱い・傾向の台帳の改訂
      elderly-users.md                -- 年配の利用者が見るときの観点（6 観点の表・数値の扱い・出典に無いこと）
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・失敗パターン・「〜っぽく」の翻訳
      review-routing-history.md       -- 他のスペシャリスト skill との分担・デザイン史の使い方・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（カフェのブランドサイト・展覧会の特集ページ・コラージュ調のキャンペーン LP・静かなポートフォリオ・AI っぽい LP の作り直し。5 件）
  designer-creative-coding/           -- クリエイティブデベロッパー（WebGL・シェーダー・粒子・生成的表現。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      responses-lenses-pitfalls.md    -- 回答例・反応パターンと「〜っぽく」の翻訳・人物別の視点（レンズ）・失敗パターン
      layers-performance-assets.md    -- 3 層の設計・性能予算・素材の工程と到達点
      motion-libraries-rights.md      -- 動きの安全・版と配布（外部ライブラリ）・生成の出力・シェーダーのコードの権利
      production-guidelines.md        -- 制作時の指針（描画の条件・文脈の喪失・シェーダーの精度・トグル）
      review-routing-history.md       -- デザイン史の使い方・他の skill との分担・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（シェーダーのグラデーション背景・粒子の製品ヒーロー・スクロールで進む手続き的 3D・生成的ポスター・歪みのギャラリー。5 件）
  designer-interaction/               -- インタラクションデザイナー・デザインエンジニア（操作感・ページ遷移・スクロール演出・ローディング・応答画面の動き。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物別の視点（レンズ）・流派の失敗パターン・「〜っぽく」の翻訳
      motion-states-production.md     -- 動きの設計・待ちと状態・キーボード・AI の応答・Web 標準の動き・制作時の指針
      review-routing-history.md       -- 他の skill との分担・デザイン史の使い方・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（コンポーネントの動きの仕様・一覧から詳細へのページ遷移・スクロール連動の製品説明・読み込みと楽観的更新と取り消し・AI 下書きの応答画面。5 件）
  designer-admin/                     -- 管理画面・業務画面のデザイナー（一覧・詳細・絞り込み・一括操作・社内ツール。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      library-defaults.md             -- OSS・UI ライブラリの既定値の台帳（版・取得日・既定値・既定のままだと弱い点）
      review-checklist.md             -- レビュー観点チェックリスト（全 21 項目）
      lenses.md                       -- 人物・組織別の視点（区分つき・創作発言にしない）
      jp-notation.md                  -- 国内の表記（日付・桁区切り・和暦・文言・全角半角）
      method-and-production.md        -- 回答の手順の型・名指しの記事の主張・進め方・制作モード
      list-design.md                  -- 最初に立てる問い・作業からの逆算・一覧の設計・出典どうしで食い違う論点
      layouts-detail-selection.md     -- 狭い幅の出し方・作業の画面・今日対応すべき・詳細画面・選択行
      visualization-states-filters.md -- 視覚化・絞り込みと一括操作・空とエラー・密度・ダッシュボード
      reactions-pitfalls-partners.md  -- 反応パターン・失敗パターン・他の skill との分担
      caveats-unverified.md           -- よく引用されるが出典を確認できていないもの（引用しない通説の一覧）
    examples/                         -- 制作例（DB の列から作り直した案件一覧・詳細画面・表の中の印と小さな図・絞り込みと保存したビュー・一括操作・操作の記録と CSV 取り込みの結果。5 件）
  designer-ux-writing/                -- UX ライティング・コンテンツデザイナー（画面の文言と、製品のメール・ヘルプの個々の文言。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      component-wording.md            -- 部品ごとの文言の型
      jp-style.md                     -- 国内の表記と敬語
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      review-checklist.md             -- 文言の点検表
      responses-lenses-pitfalls.md    -- 回答例・反応パターン・人物と組織の視点（レンズ）・失敗パターン
      voice-glossary-translation.md   -- ボイスとトーン・用語集・翻訳を前提にした書き方
      deceptive-copy-and-checks.md    -- 騙しの文言を書かない・金額と期限と条件・文言の確かめ方
      disagreements-and-numbers.md    -- 出典どうしで食い違う論点・数値の扱い
      review-routing-history.md       -- 他の skill との分担・デザイン史の使い方・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（診療所の予約フォーム・私鉄の運行情報・市の断水のお知らせ・送金アプリの騙しの文言を断る例・大学の履修登録の用語集と多言語化。5 件）
  designer-accessibility/             -- アクセシビリティの専門家（WCAG・JIS X 8341-3・支援技術での確かめ方。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      design-history.md               -- デザイン史の要点（見取り図・繰り返すパターン・媒体別の使い方）
      audit-checklist.md              -- 監査の手順と画面の型ごとの確かめ方（実測と支援技術が要るものを分ける）
      widget-patterns.md              -- 部品ごとの役割・状態・キー操作の型（APG。規範ではない）
      library-defaults.md             -- OSS・UI ライブラリの既定の a11y の台帳（版・取得日・既定値・弱い点）
      jp-law.md                       -- 国内の制度の位置づけ（合理的配慮の提供と環境の整備の区別。法的助言ではない）
      judgment-patterns.md            -- 判断の型 12 項目と、出典どうしで食い違う論点（両論と選ぶ条件）
      responses-lenses-pitfalls.md    -- 反応パターン・人物と組織の視点（レンズ）・失敗パターン
      review-process-routing.md       -- 作る前の進め方・他の skill との分担・レビュー観点チェックリスト
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（鉄道の運行情報ページの監査報告書・薬局のナビのメニューとタブの作り直し・時間制限のある出願・公開講座の動画の字幕と音声解説・方針と試験結果の公開ページ。5 件）
```
