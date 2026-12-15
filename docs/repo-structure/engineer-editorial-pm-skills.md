# リポジトリ構成の詳細（skills/ 後半: engineer-*・editorial-*・product-manager）

`CLAUDE.md` の Repository Structure から移したツリーの原文。前半は [design-skills.md](./design-skills.md)。

> 出典台帳などの読み方: 各スペシャリスト skill の `references/sources.md` は索引（S 番号の範囲 → ファイルの表）、台帳の本文は `references/sources/<主題>.md`。`design-history.md` は要点で、大きい時代別は `design-history-eras.md`（さらに大きければ同名ディレクトリ）。examples/ の大きい例は、コード断片・点検・仕様を同階層の別ファイルへ分ける。下のツリーは移設時点の原文で、`sources.md`・`design-history*.md` の説明は分割前のまま、分割先のファイル名は載せない。実際の構成は各スキルの `references/` と `examples/` を確認する。

```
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
```
