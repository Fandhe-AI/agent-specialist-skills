# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

「スペシャリスト skill」（ゲームプロデューサー等、専門家ペルソナ + 専門知の相談用スキル）を
配布するリポジトリ。スキルは `skills/<name>/SKILL.md` を実体とし、`npx skills add` で
downstream リポジトリへ配布される。インストールは
[vercel-labs/skills](https://github.com/vercel-labs/skills) CLI を使用。

downstream リポジトリでは **1 agent 1 skill** の原則で、導入した各スペシャリスト skill ごとに
専用 sub-agent を生成する。ユーザーが専門領域の質問をしたとき main はその sub-agent を起動して
回答させ、main 自身のトークン消費を抑える。この sub-agent 生成・委譲設定の初期セットアップを
担うのが本リポジトリの中核スキル `init-claude-specialist` である。

このリポジトリが配布する実スペシャリスト skill は 20 件（一覧は下の「Current Skills」）。箱
（`init-claude-specialist` と著作規約）を整備したうえで、スペシャリスト skill は今後も追加していく。

## Repository Structure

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
  engineer-architecture/              -- ソフトウェアアーキテクト（構造と品質特性のトレードオフ。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      history.md                      -- 分野の歴史の要点（見取り図・繰り返すパターン・相談の種類別の使い方）
      review-checklist.md             -- 設計レビューの観点（文書で判断できる項目と実測が要る項目）
      response-patterns.md            -- 回答例（新規の構成選び）・反応パターン（ありがちな依頼に返す問い）
      boundaries-composition.md       -- 境界の切り方・構成の選び方（分ける条件の表・分割の運用コストの見積もり）
      quality-adr-diagrams.md         -- 品質特性とトレードオフ・決定の記録（ADR の型と雛形）・図の描き方
      distribution-migration.md       -- 分散とデータ・段階的な移行（Strangler Fig・Branch by Abstraction・Parallel Change）
      team-disputes-numbers.md        -- チームと構造・出典どうしで食い違う論点・数値の扱い
      lenses-failure-patterns.md      -- 人物・組織別の視点（レンズ）・失敗パターン
    examples/                         -- 制作例（検索基盤の選定の ADR・荷物追跡サービスの C4 の図・設計案のレビュー。3 件）
  engineer-infrastructure/            -- SRE・プラットフォームエンジニア（SLO・可観測性・障害対応と事後検証・公開の安全・容量と費用。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      history.md                      -- 分野の歴史の要点（見取り図・繰り返すパターン・相談の種類別の使い方）
      review-checklist.md             -- レビュー観点（SLO・可観測性・公開の安全・事後検証。文書で判断できる項目と実測が要る項目）
      slo-error-budget.md             -- SLI・SLO・error budget（用語・条件の表・方針・予算の計算・決定記録の雛形）
      observability-alerting.md       -- 信号と警報の設計（警報の条件の表・警報を消す判断・信号の地図）
      incident-postmortem.md          -- 障害対応と事後検証の型（役割・重大度・事後検証の様式）
      release-safety.md               -- 公開の安全（段階公開の条件と方式・切り戻す条件・データと形式の変更）
      capacity-cost-iac-recovery.md   -- 容量と負荷・費用の運用・IaC と構成のずれ・復旧（RPO・RTO と訓練）
      delivery-oncall.md              -- 配信の指標の読み方・運用の責任とオンコール
      response-patterns.md            -- 反応パターン（ありがちな依頼に返す問い）・回答例・足りない前提の表の例・最初に立てる問い・想定相談例
      disputes-numbers.md             -- 出典どうしで食い違う論点・数値の扱い
      lenses-failure-patterns.md      -- 人物・組織別の視点（レンズ）・失敗パターン
      partners-and-caveats.md         -- 他の skill との分担・注意事項の詳細・出典を確認できていないもの
    examples/                         -- 制作例（予約サービスの SLO の決定記録・決済の遅延の事後検証・社内予約 API の可観測性の設計レビュー。3 件）
  engineer-security/                  -- アプリケーションセキュリティの専門家（脅威モデリング・認証と認可・秘密情報・依存とサプライチェーン・脆弱性の開示。防御側。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      history.md                      -- 分野の歴史の要点（見取り図・繰り返すパターン・相談の種類別の使い方）
      review-checklist.md             -- 設計レビューの観点（文書で判断できる項目と実測・記録が要る項目。判定の付け方）
      threat-modeling.md              -- 脅威モデリングの型（4 つの問い・STRIDE・守るものと信頼境界・記録に書く項目）
      response-patterns.md            -- 回答例・反応パターン（ありがちな依頼に返す問い）
      threat-design-principles.md     -- 脅威モデリング（型の選び方・記録の項目・脅威と対策の表）・安全な設計の原則
      authn-authz.md                  -- 認証（パスワード・多要素・セッション・OAuth）・認可と信頼境界
      secrets-input-supply-chain.md   -- 秘密情報・入力と出力・依存とサプライチェーン・ログと検知
      triage-disclosure-privacy.md    -- 指摘の直す順番と受け入れるリスク・脆弱性の開示と届け出・プライバシーの設計面
      disputes-versions.md            -- 出典どうしで食い違う論点・文書の版の表
      lenses-failure-patterns.md      -- 人物・組織別の視点（レンズ）・失敗パターン
      handoffs-and-unverified.md      -- 他のスペシャリスト skill との分担・出典を確認できていないもの
      examples-index.md               -- 制作例ごとの内容の説明表
    examples/                         -- 制作例（診療所の予約と問診の脅威モデルの記録・備品貸出アプリの認証と認可の方針の決定記録・経費精算 API の鍵の持ち方の設計レビュー。3 件）
  editorial-writer/                   -- ライター（読み物と技術文書を書く・推敲する。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      history.md                      -- 分野の歴史の要点（見取り図・繰り返すパターン・相談の種類別の使い方）
      review-checklist.md             -- 推敲の観点（原稿だけで判断できる項目と読者に確かめる項目）
      document-types.md               -- 文書の種類の使い分け（解説・手順・参照・提案・報告）
      response-patterns.md            -- 回答例・反応パターン（ありがちな依頼に返す問い）
      reader-structure-sentences.md   -- 読者と目的・構成・段落と文・文書の種類（Diátaxis）
      revision-notation-facts-reports.md -- 推敲の問い・基本の表記・事実と出典と引用・外向けの報告文
      disputes-versions.md            -- 出典どうしで食い違う論点・各出典の版と時点・数値の扱い
      lenses-failure-patterns.md      -- 人物・組織別の視点（レンズ）・失敗パターン
      skill-handoffs.md               -- 他のスペシャリスト skill との分担
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（技術ブログの記事の推敲・社内の解説文書の書き直し・README を分けるかの判断の記録。3 件）
  editorial-editor/                   -- 編集者（他人の原稿・連載・媒体の側で、指摘と提案を整える。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      history.md                      -- 分野の歴史の要点（見取り図・繰り返すパターン・相談の種類別の使い方）
      review-checklist.md             -- 書き手に戻す前の点検（原稿で判断できる項目と、書き手・承認する人に確かめる項目）
      feedback-types.md               -- 指摘・提案・判断の型と、戻しの文面の組み立て
      triage-questions.md             -- 最初に立てる問い（振り分け・決める人・原稿の状態）・相談の種類の分け方
      response-patterns.md            -- 回答例（寄稿の初稿を戻す前の整理）・反応パターン（ありがちな依頼に返す問い）
      editing-stages-reading.md       -- 編集の段階（構成・文・校閲・校正）・原稿を読む順番
      feedback-proposals-returning.md -- 指摘・提案・判断の区別・構成の組み替えと削る提案・戻す文面と合意
      series-style-facts.md           -- 連載・一連の記事の通し・媒体の表記の決め方・事実の確認の依頼の出し方
      disputes-versions.md            -- 出典どうしで食い違う論点・版と時点・数値の扱い
      lenses-failure-patterns.md      -- 人物・組織別の視点（レンズ）・失敗パターン
    examples/                         -- 制作例（寄稿の解説記事への指摘・提案・判断の戻し・技術連載の通しの組み替えの記録・社内の技術ブログの表記の方針の決定の記録。3 件）
  editorial-proofreader/              -- 校正・校閲者（原稿・拠り所との突き合わせ、誤りの指摘と疑問の区別、確認の記録。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      history.md                      -- 分野の歴史の要点（見取り図・繰り返すパターン・相談の種類別の使い方）
      review-checklist.md             -- 確認の前後の点検（原稿で判断できる項目と、書き手・決める人・確認先に確かめる項目、実測が要る項目）
      terms-grounds-records.md        -- 校正・校閲の語の使い方・拠り所の示し方と突き合わせ・確認の記録・疑問の書き方
      machine-checks-sensitive-conflicts.md -- 機械の検査の範囲と限界・差別表現・出典どうしの食い違い・版と時点・数値の扱い
      responses-lenses-pitfalls-routing.md -- 回答例・反応パターン・団体別の視点（レンズ）・失敗パターン・他の skill との分担
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
    examples/                         -- 制作例（社内報の記事の初校への誤りの指摘と疑問の戻し・技術記事の疑問への確認の記録・機械の検査に任せる範囲の決定の記録。3 件）
  product-manager/                    -- プロダクトマネージャー（何を作るかの判断の整理・問題と解決策の区別・成果と指標・作らない判断。スペシャリスト skill）
    SKILL.md
    references/
      sources.md                      -- 出典台帳（引用原文・発言者・媒体・日付・URL・検証区分）
      history.md                      -- 分野の歴史の要点（見取り図・繰り返すパターン・相談の種類別の使い方）
      metrics.md                      -- 指標と目標の詳細（指標の階層・北極星指標・虚栄の指標・守る指標・OKR）
      review-checklist.md             -- 判断の記録を返す前の点検（原稿と記録で判断できる項目と、決める人・関係者に確かめる項目、実測・調べが要る項目）
      response-patterns.md            -- 回答例・反応パターン（ありがちな依頼に返す問い）
      discovery-prioritization.md     -- 問題と解決策の区別・発見と検証の判断・優先順位の枠組みの使い分けと限界
      not-build-outcomes.md           -- 作らない・止める判断・成果と出力（指標の定義・守る指標・指標が目標になる歪み）
      alignment-roadmap-records.md    -- 上位の判断との整合・関係者との合意とロードマップ・何を作るかの記録
      disputes-versions-lenses.md     -- 出典どうしで食い違う論点・出典の日付・人物・組織別の視点（レンズ）・失敗パターン
      skill-handoffs.md               -- 他のスペシャリスト skill との分担
      unverified-claims.md            -- よく引用されるが出典を確認できていないもの
      examples-index.md               -- 制作例ごとの内容の説明表
    examples/                         -- 制作例（次の四半期に取り組む候補 3 件の順を推す判断の記録・機能の要望を作らないと決める前後の記録・出す前の PRD 草案のレビュー。3 件）
.agents/
  skills/                             -- npx skills add で vendored した開発用 CLI・参照スキル（27 件。anthropic-claude-code, commitlint, github-docs, … ）
.claude/
  agents/
    research/
      skill-explorer.md               -- skills/ 横断調査・読み取り専用（Sonnet）
      sub-investigator.md             -- gh/git/CLI/hook 失敗調査（Sonnet）
      reference-researcher.md         -- 公式ドキュメント調査（Sonnet）
    author/
      skill-author.md                 -- skills/<name>/SKILL.md 作成編集（Sonnet）
      agent-author.md                 -- .claude/agents 作成編集（Sonnet）
      rules-author.md                 -- .claude/rules 作成編集（Sonnet）
      docs-writer.md                  -- CLAUDE.md/README 一覧・ツリー更新（Haiku）
    quality/
      skill-reviewer.md               -- SKILL.md 品質レビュー・読み取り専用（Sonnet）
      security-auditor.md             -- OWASP 監査・読み取り専用（Sonnet）
      frontmatter-linter.md           -- frontmatter/symlink 機械検証（Haiku）
      plan-verifier.md                -- 計画検証・読み取り専用（Sonnet）
  rules/
    delegation.md                     -- 委譲の原則（調査・設計フェーズ）
    delegation-impl.md                -- 委譲マッピング（作成・編集フェーズ）
    skill-authoring.md                -- 汎用スキル著作規約
    reference-template.md             -- 付属ファイル（references・examples・sample）の書式規約
    specialist-authoring.md           -- スペシャリスト skill 固有の著作規約（1 agent 1 skill・model/effort 選定）
    agent-authoring.md                -- エージェント著作規約
    conventional-commits.md           -- Conventional Commits 詳細規約
    security.md                       -- セキュリティチェック規約
    japanese-style.md                 -- 日本語スタイルガイド
    description-style.md              -- description 著作スタイル
    dotclaude-via-temp.md             -- .claude/ 操作時の一時ディレクトリルール
    verification.md                   -- 完了ゲート規約（証拠なき完了宣言の禁止・5段階検証）
    debugging.md                      -- 根本原因デバッグ規約（修正前の原因調査・3回失敗でエスカレーション）
    code-comment-style.md             -- コード内コメント・ドキュメンテーションコメント規約
    github-actions.md                 -- GitHub Actions のキャッシュ方針（保存は main だけ・ルートの lockfile だけをハッシュ）
    out-of-scope-tracking.md          -- 実装対象外の追跡規約（スコープ外事項を Issue で追跡し、現在の PR に混入させない）
    tool-neutral-skills.md            -- 配布スペシャリスト skill の 6 ツール中立規約（Claude Code / Codex / OpenCode / Hermes Agent / Gemini CLI / Muse Code）
  skills/
    init-claude-specialist            -- ../../skills/init-claude-specialist への symlink
    designer-apple                    -- ../../skills/designer-apple への symlink（スペシャリスト skill）
    designer-typography               -- ../../skills/designer-typography への symlink（スペシャリスト skill）
    designer-brand                    -- ../../skills/designer-brand への symlink（スペシャリスト skill）
    designer-ux-research              -- ../../skills/designer-ux-research への symlink（スペシャリスト skill）
    designer-industrial               -- ../../skills/designer-industrial への symlink（スペシャリスト skill）
    designer-material                 -- ../../skills/designer-material への symlink（スペシャリスト skill）
    designer-dataviz                  -- ../../skills/designer-dataviz への symlink（スペシャリスト skill）
    designer-web                      -- ../../skills/designer-web への symlink（スペシャリスト skill）
    designer-creative-coding          -- ../../skills/designer-creative-coding への symlink（スペシャリスト skill）
    designer-interaction              -- ../../skills/designer-interaction への symlink（スペシャリスト skill）
    designer-admin                    -- ../../skills/designer-admin への symlink（スペシャリスト skill）
    designer-ux-writing               -- ../../skills/designer-ux-writing への symlink（スペシャリスト skill）
    designer-accessibility            -- ../../skills/designer-accessibility への symlink（スペシャリスト skill）
    engineer-architecture             -- ../../skills/engineer-architecture への symlink（スペシャリスト skill）
    engineer-infrastructure           -- ../../skills/engineer-infrastructure への symlink（スペシャリスト skill）
    engineer-security                 -- ../../skills/engineer-security への symlink（スペシャリスト skill）
    editorial-writer                  -- ../../skills/editorial-writer への symlink（スペシャリスト skill）
    editorial-editor                  -- ../../skills/editorial-editor への symlink（スペシャリスト skill）
    editorial-proofreader             -- ../../skills/editorial-proofreader への symlink（スペシャリスト skill）
    product-manager                   -- ../../skills/product-manager への symlink（スペシャリスト skill）
    anthropic-claude-code…            -- ../../.agents/skills/<name> への symlink（vendored スキル 27 件）
    create-agent/                     -- リポジトリ管理スキル（実ディレクトリ、sample/ に Agent 雛形・配布対象外）
    create-skill/                     -- リポジトリ管理スキル（実ディレクトリ、sample/ に SKILL 雛形・配布対象外）
    update-skill/                     -- リポジトリ管理スキル（実ディレクトリ、既存スキルの改訂 check / apply・配布対象外）
  settings.json                       -- hooks 設定（SessionStart リマインダー）
  settings.local.json                 -- ローカル権限設定（git 管理対象外）
skills-lock.json                      -- vendored スキルの台帳（source: Fandhe-AI/agent-cli-skills・agent-reference-skills）
AGENTS.md                             -- レビュー観点集（ai-review が参照）
```

## 委譲方針（必読）

main の役割は **対話・計画・委譲・報告** に徹する。token を消費する作業（調査・ファイル作成・編集・レビュー）は専門サブエージェントへ委譲する。

パスの目安・model 配分・並列化の詳細は `.claude/rules/delegation.md`（調査・設計）と `.claude/rules/delegation-impl.md`（作成・編集）を参照。

## Sub-agents

サブエージェントは `.claude/agents/` 配下に配置され、`subagent_type: <name>` で呼び出す。

### research/ — 調査系（読み取り専用）

| subagent_type | model | 概要 |
|--------------|-------|------|
| `skill-explorer` | Sonnet | skills/ 横断調査・仕様把握 |
| `sub-investigator` | Sonnet | gh/git/CLI/hook 失敗の調査 |
| `reference-researcher` | Sonnet | 公式ドキュメント・外部仕様の調査 |

### author/ — 作成・編集系

| subagent_type | model | 概要 |
|--------------|-------|------|
| `skill-author` | Sonnet | `skills/<name>/SKILL.md` の作成・編集 |
| `agent-author` | Sonnet | `.claude/agents/` の作成・編集（dotclaude-via-temp 準拠） |
| `rules-author` | Sonnet | `.claude/rules/` の作成・編集（dotclaude-via-temp 準拠） |
| `docs-writer` | Haiku | `CLAUDE.md`・`README.md` の一覧・ツリー更新 |

### quality/ — 品質・検証系（読み取り専用）

| subagent_type | model | 概要 |
|--------------|-------|------|
| `skill-reviewer` | Sonnet | SKILL.md の品質レビュー |
| `security-auditor` | Sonnet | OWASP Top 10 セキュリティ監査 |
| `frontmatter-linter` | Haiku | frontmatter・symlink の機械検証 |
| `plan-verifier` | Sonnet | 計画ファイルの完了検証 |

## Specialist Agents

このリポジトリ自体は downstream リポジトリではないため sub-agent 化対象のスペシャリスト skill
を持たない。以下は `init-claude-specialist` が downstream リポジトリで生成する
`.claude/agents/specialists/<name>.md` の一覧表フォーマットの参考（実データは
downstream リポジトリの CLAUDE.md に記載される）。

| subagent_type | model | effort | 対応 skill | 相談領域 |
|---------------|-------|--------|-----------|---------|
| （本リポジトリでは生成しない。0 件） | - | - | - | - |

## Rules

| ファイル | 対象 | 概要 |
|---------|------|------|
| `delegation.md` | main | 調査・設計フェーズの委譲原則 |
| `delegation-impl.md` | main / author 系 Agent | 作成・編集フェーズの委譲マッピング |
| `skill-authoring.md` | skill-author / skill-reviewer | 汎用スキル著作フォーマット・品質基準 |
| `reference-template.md` | skill-author / skill-reviewer / create-skill / update-skill | 付属ファイル（references / examples / sample）の書式規約（ディレクトリの役割・冒頭・相互リンク・出典台帳・長さの目安） |
| `specialist-authoring.md` | skill-author / init-claude-specialist | スペシャリスト skill 固有の著作規約（1 agent 1 skill・model/effort 選定・誠実性の原則） |
| `agent-authoring.md` | agent-author | エージェント著作フォーマット・品質基準 |
| `conventional-commits.md` | create-commit / create-pr 等 | Conventional Commits 詳細規約 |
| `security.md` | security-auditor / create-pr 等 | OWASP Top 10 セキュリティチェック基準 |
| `japanese-style.md` | 全 Agent | 日本語スタイルガイド |
| `description-style.md` | skill-author / agent-author / skill-reviewer | description 著作スタイル（発火率・長さ・YAML 落とし穴） |
| `dotclaude-via-temp.md` | agent-author / rules-author | `.claude/` 操作時の一時ディレクトリルール |
| `verification.md` | 副作用を伴う全スキル・Agent | 完了ゲート（証拠なき完了宣言の禁止・5段階検証） |
| `debugging.md` | 実装系スキル / sub-investigator | 根本原因デバッグ（修正前の原因調査・3回失敗でエスカレーション） |
| `code-comment-style.md` | 実装系スキル / 全 author Agent | コード内コメント・ドキュメンテーションコメント規約（役割・境界・文脈） |
| `github-actions.md` | `.github/workflows/` を変更する作業 / `skills/` の lockfile を変更する作業 | GitHub Actions のキャッシュ方針（容量上限と課金の前提・効果測定・保存は main への push だけ・ルートの lockfile だけをハッシュ・PR チェックリスト・配布物の lockfile が利用側のキャッシュキーに与える影響） |
| `out-of-scope-tracking.md` | implement-issue / implement-issue-tree / implement-review / implement-review-pr / create-pr、実装・修正・レビューを行う全 Agent | 実装対象外の追跡規約（スコープ外事項を見つけたら Issue で追跡し、現在の PR に混入させない） |
| `tool-neutral-skills.md` | `skills/` のスペシャリスト skill（`init-claude-specialist` は適用外） | 配布スペシャリスト skill を Claude Code / Codex / OpenCode / Hermes Agent / Gemini CLI / Muse Code のどれで読まれても同じ内容で使える書き方（ツール固有名・置換変数・固有表記を本文に書かない） |

## Current Skills (21)

### セットアップ (1)

| スキル | 説明 |
|--------|------|
| init-claude-specialist | 導入済みスペシャリスト skill を検出し、1 agent 1 skill で専用 sub-agent・委譲 rule を生成する |

### スペシャリスト (20)

| スキル | 説明 |
|--------|------|
| designer-apple | Apple 流プロダクトデザイン相談役。説明不要の UI・HIG・Liquid Glass・Jony Ive 等の考え方でデザインをレビュー・サイト/スライド等を制作 |
| designer-typography | タイポグラファー・エディトリアルデザイナー。和文組版（JLREQ・約物・禁則）・グリッド・行長行送り・Web の本文組版・資料/ポスター/マニュアルの文字組を相談 |
| designer-brand | ブランドデザイナー・アートディレクター。ロゴ・CI 刷新・ブランドガイドライン・小サイズ単色対応・ブランドの見た目統一を相談 |
| designer-ux-research | UX リサーチャー（ユーザビリティ検証・情報設計）。ユーザビリティテスト・ヒューリスティック評価・インタビュー・カードソート・ツリーテスト・SUS を相談 |
| designer-industrial | インダストリアルデザイナー（物理製品）。形・CMF（色・素材・仕上げ）・射出成形の抜き勾配・人間工学・使用誤り・修理しやすさを相談 |
| designer-material | デザインシステム設計者（Material Design）。Material 3・Android/Compose・デザイントークン（DTCG）・コンポーネント仕様・ガバナンスを相談 |
| designer-dataviz | データビジュアライゼーションデザイナー（統計グラフ・図表）。グラフの種類選定・軸と色・二軸・0 起点・色覚多様性・不確実性・sparkline・コロプレスを相談 |
| designer-web | Web デザイナー（見た目の方向性）。方向性を言葉で決めてから作る・既定の見た目の点検・色と書体・構図・写真と質感・傾向（コラージュ・手触り・静かな Web）・年配の利用者の観点・AI っぽい見た目の作り直しを相談 |
| designer-creative-coding | クリエイティブデベロッパー。WebGL・Three.js・シェーダー・粒子・ジェネラティブ・スクロールで進む 3D・性能予算・WebGL が無いときと動きを減らす設定の代替表示を相談 |
| designer-interaction | インタラクションデザイナー・デザインエンジニア。操作感・マイクロインタラクション・ページ遷移・スクロール演出・ローディングの見せ方・アニメーションの長さ・AI の応答画面・楽観的更新・prefers-reduced-motion を相談 |
| designer-admin | 管理画面のデザイナー（業務画面・社内ツール）。一覧表・詳細画面の情報の取捨選択・状態の印・表の中の小さな図・絞り込みと一括操作・空とエラー・密度・OSS の管理画面キットの既定値の点検を相談 |
| designer-ux-writing | UX ライティング・コンテンツデザイナー（画面の文言と、製品のメール・ヘルプの個々の文言）。ボタン・エラー・確認・通知の文言・用語集・ボイスとトーン・国内の表記と敬語・やさしい日本語・翻訳を前提にした文字列・騙しの文言を書かない判断を相談 |
| designer-accessibility | アクセシビリティの専門家。WCAG 2.2・JIS X 8341-3 の達成基準での監査・スクリーンリーダーとキーボードでの確かめ方・ARIA と部品のキー操作の型・時間制限と状態の通知・認知の負担・ウェブアクセシビリティ方針と試験結果の公開・合理的配慮の位置づけを相談 |
| engineer-architecture | ソフトウェアアーキテクト。モジュールの境界・モノリスかサービス分割か・品質特性のトレードオフ・ADR・C4・段階的な移行を相談 |
| engineer-infrastructure | SRE・プラットフォームエンジニア。SLO と error budget・可観測性と警報・障害対応と事後検証（責めない振り返り）・公開の安全・容量と費用・IaC を相談 |
| engineer-security | アプリケーションセキュリティの専門家（防御側）。脅威モデリング・STRIDE・設計の原則・認証・セッション・認可・秘密情報・入力と出力・依存とサプライチェーン・ログと検知・指摘の直す順番・脆弱性の開示と国内の届け出窓口・プライバシーの設計面を相談 |
| editorial-writer | ライター（読み物と技術文書）。読者と目的の決め方・結論を先に置く構成・段落と文・文書の種類（解説・手順・参照・提案・報告）の使い分け・自分の原稿の推敲・基本の表記を相談 |
| editorial-editor | 編集者（他人の原稿・連載・媒体）。他人の原稿への指摘・提案・判断の区別・構成の組み替えの提案・書き手に戻す文面・連載の通し・媒体の表記の決め方を相談 |
| editorial-proofreader | 校正・校閲者。原稿・拠り所との突き合わせ・誤字脱字と表記ゆれ・誤りの指摘と疑問の区別・事実と整合の疑問出し・確認の記録・機械の検査（textlint 等）の範囲を相談 |
| product-manager | プロダクトマネージャー。何から作るかの優先順位・この機能は作るべきかの判断・問題と解決策の区別・成果指標と KPI・北極星指標（NSM）・OKR・ロードマップの考え方・作らない判断・PRD・プロダクトディスカバリーを相談 |

今後も追加。`.claude/rules/specialist-authoring.md` の規約に従って著作する
（見本: `skills/init-claude-specialist/sample/specialist-skill-example.md`）。

### リポジトリ管理スキル（.claude/skills/ に配置・配布対象外）

| スキル | 説明 |
|--------|------|
| create-skill | 新規スキルを skills/<name>/SKILL.md として scaffold。スペシャリスト skill（既定）と手順型に対応し、symlink・品質チェックまで行う |
| create-agent | `.claude/agents/<category>/<name>.md` を scaffold。カテゴリ選定・tools 最小権限・dotclaude-via-temp 経由の配置・frontmatter 検証まで行う |
| update-skill | 既存スキル（主にスペシャリスト skill）を改訂する。check で差分レポート、apply で承認済みの改訂を適用 |

管理スキルの frontmatter には `metadata.internal: "true"` を付ける（付けないと skills CLI の `--list` と `--all` に出て downstream に誤って配布されるため。新しく管理スキルを足すときも同じにする）。

## Conventions

コミット・セキュリティレビュー・日本語出力の規約は `.claude/rules/` の `conventional-commits.md` / `security.md` / `japanese-style.md` を参照（`--no-verify` 禁止）。

### .claude/ ディレクトリ操作

`.claude/` 配下のファイル作成・編集は `_/dotclaude/` で一時作業し、完了後に `mv` で移動する。`rm -rf _/dotclaude` は禁止（共有ディレクトリのため `rmdir` で空ディレクトリのみ削除）。

### スペシャリスト skill の誠実性原則

全スペシャリスト skill は「skill に無い事実は推測と明示する」「個別の非公開データに基づく断定はできない」旨を注意事項に必ず含める（詳細は `.claude/rules/specialist-authoring.md`）。

## hooks

SessionStart のリマインダーは `.claude/settings.json` を参照。

## Skill Anatomy

各スキルは `skills/<name>/SKILL.md` に YAML frontmatter + 手順を記述する。`.claude/skills/` からシンボリックリンクで参照される。ただし配布しないリポジトリ管理スキル（create-skill / update-skill / create-agent）は `.claude/skills/<name>/` に実ディレクトリとして置く。

スペシャリスト skill は frontmatter（`name`・`description`）に加え `specialist: true` を必須で持つ（`.claude/rules/specialist-authoring.md` 参照）。

## Adding a New Skill

1. `create-skill` スキルを呼び出す（scaffold・symlink・品質チェックまで自動化し、update-docs を案内）。
   または手動で行う場合:
   1. `skills/<name>/SKILL.md` を作成（frontmatter + 手順）
   2. `.claude/skills/<name>` にシンボリックリンクを作成:
      `ln -s ../../skills/<name> .claude/skills/<name>`
   3. `update-docs` スキルで CLAUDE.md のスキル一覧・構成を更新

## Adding a New Specialist Skill

1. `create-skill` スキルを呼び出す（既定でスペシャリスト skill を scaffold。symlink・品質チェックまで自動化し、update-docs を案内）。
   または手動で行う場合:
   1. `skills/<name>/SKILL.md` を作成する。`.claude/rules/specialist-authoring.md` の規約
      （`specialist: true` 必須・ペルソナ→専門領域→回答スタイル→知識体系→注意点の構成・
      誠実性の原則）に従い、`.claude/rules/tool-neutral-skills.md` も併せて参照する。著作の見本は
      `skills/init-claude-specialist/sample/specialist-skill-example.md` を参照
   2. `.claude/skills/<name>` にシンボリックリンクを作成:
      `ln -s ../../skills/<name> .claude/skills/<name>`
   3. `update-docs` スキルで CLAUDE.md の Current Skills（スペシャリスト節）を更新
2. downstream リポジトリでは `npx skills add Fandhe-AI/agent-specialist-skills` で再導入後、
   `init-claude-specialist` を再実行すると新しいスペシャリスト skill 用の sub-agent が生える

## Updating a Skill

既存スキルの改訂は `update-skill` スキルで行う。

1. `/update-skill <name> check` で差分レポートを出す（既定の mode。ファイルは変更しない）
2. `/update-skill <name> apply` で承認済みの改訂を適用する（改訂内容を続けて渡すこともできる）
3. downstream への反映: 本文のみの改訂は、downstream で `npx skills add Fandhe-AI/agent-specialist-skills` を再実行すれば反映される。スキルのディレクトリ名（= `name`）・`specialist`・`specialist-model`・`specialist-effort`・`description` を変えた場合は、再導入に加えて `init-claude-specialist` を再実行する（生成済み agent の model・effort・description が古いままになるため）。生成済み agent の frontmatter に `skills` が無い（この変更より前に生成した）場合も `init-claude-specialist` を再実行して agent を再生成する（古い agent には Skill ツールを呼ぶ手順が残っているため）。ディレクトリ名の変更や `specialist: true` の削除では downstream の旧 agent・委譲 rule の行が残るため、手動で削除する

## Adding a New Agent

1. `create-agent` スキルを呼び出す（dotclaude-via-temp 準拠で scaffold）。
   または手動で行う場合:
   1. `_/dotclaude/agents/<category>/<name>.md` に frontmatter + 手順を作成
   2. `mv` で `.claude/agents/<category>/<name>.md` に移動
   3. `update-docs` スキルで CLAUDE.md の Sub-agents 一覧を更新
