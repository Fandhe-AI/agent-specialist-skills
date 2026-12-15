# Agent Specialist Skills

Fandhe-AI 組織の「スペシャリスト skill」（ゲームプロデューサー等、専門家ペルソナ + 専門知の相談用スキル）配布リポジトリです。downstream リポジトリでは **1 agent 1 skill** の原則に従い、導入した各スペシャリスト skill ごとに専用 sub-agent を生成します。ユーザーが専門領域の質問をしたとき main はその sub-agent を起動して回答させ、main 自身のトークン消費を抑えます。この初期セットアップを担う中核スキルが `init-claude-specialist` です。

インストールには [vercel-labs/skills](https://github.com/vercel-labs/skills) CLI を使用します。

## 使い方 — スキルの追加

```bash
# スキル一覧を表示
npx skills add Fandhe-AI/agent-specialist-skills --list

# 特定のスキルを追加（例: init-claude-specialist）
npx skills add Fandhe-AI/agent-specialist-skills --skill init-claude-specialist

# 全スキルを追加
npx skills add Fandhe-AI/agent-specialist-skills --all
```

デフォルトではシンボリックリンクとして `.claude/skills/` に追加されます。`--copy` でファイルコピー、`-g` でグローバル (`~/.claude/skills/`) にインストールできます。

導入後、downstream リポジトリのルートで `init-claude-specialist` を実行すると、導入済みのスペシャリスト skill ごとに `.claude/agents/specialists/<name>.md` が生成され、委譲 rule（`.claude/rules/specialist-delegation.md`）が整備されます。

### Codex・OpenCode・Hermes Agent・Gemini CLI・Muse Code で使う

スペシャリスト skill は、Claude Code に加えて 5 ツール（Codex・OpenCode・Hermes Agent・Gemini CLI・Muse Code）でもそのまま読み込めます（規約は [tool-neutral-skills.md](./.claude/rules/tool-neutral-skills.md)）。`-a codex` を付けて `.agents/skills/` に入れれば、5 ツールとも同じ場所から読みます。

```bash
# 1 回で Codex・OpenCode・Hermes Agent・Gemini CLI・Muse Code に入れる（project の .agents/skills）
npx skills add Fandhe-AI/agent-specialist-skills --skill designer-web -a codex -y
```

| ツール | 導入後に必要なこと | 根拠 |
|--------|--------------------|------|
| Codex | 追加の操作は要りません。`.agents/skills` の一覧に載ります | 姉妹リポジトリの確認と、codex-cli 0.170.0 での一覧の確認 |
| OpenCode | 追加の操作は要りません。`.agents/skills` も読みます | 姉妹リポジトリでの確認（本リポジトリでは未実測） |
| Gemini CLI | フォルダを trust します（未 trust だと project のスキルは 0 件）。`gemini skills list` で確認します | trust と一覧は実測（0.41.2） |
| Hermes Agent | `hermes skills trust` を実行します（実行前は 0 件）。`hermes skills list` で確認します。`-a hermes-agent`（`.hermes/skills`）と併用しないでください。同名が両方にあると、警告なしで両方とも一覧から消えます | 実測（v1.0.3） |
| Muse Code | workspace を trust したときだけ project のスキルが読まれます。skills CLI に agent ID が無いので `-a codex` で入れます。`.claude/skills` も走査するため、同名を両方に置くと重複し得ます。`muse skills list` で確認します | docs のみ（未導入・未実測） |

- global に入れるとき、`-a codex -g` の `~/.agents/skills` は Codex・Gemini CLI・Muse Code が読みます（出典は skills CLI と各ツールの docs で、実測ではありません）。Hermes Agent は `-a hermes-agent -g`（`~/.hermes/skills`）で入れます。
- 起動は、Hermes の docs によればスキル名のスラッシュコマンド（`/designer-web 相談文`）で呼べます。引数は `$ARGUMENTS` 置換に頼れないため、相談文を依頼として渡します（いずれも会話の中での動作は未確認です）。
- Hermes Agent は `skills.external_dirs`（`~/.hermes/config.yaml`）にディレクトリを足す方法でも読み込めます（読み取り専用）。2026-12-14 に Hermes Agent v1.0.3・skills CLI 1.10.1 で、`-a hermes-agent` の導入（プロジェクト・`-g`）と `skills.external_dirs` が一覧に出ることを確認しています。同日の同名重複の実測で、導入は `-a codex` に統一する方針に改めました。
- Gemini CLI で `AGENTS.md` を読ませるには、設定の `context.fileName` に `["AGENTS.md","GEMINI.md"]` を置きます（docs）。

`init-claude-specialist` は Claude Code の sub-agent（`.claude/agents/specialists/`）を生成するスキルのため、他の 5 ツールでは使いません。Codex・OpenCode・Hermes Agent・Gemini CLI・Muse Code ではスペシャリスト skill を直接呼び出してください。

## リポジトリ構成

Claude Code の Claude Skills として使用するスキルは、原則として `skills/` 配下に実体があり、`.claude/skills/` からシンボリックリンクで参照されます。加えて本リポジトリでは開発用に、姉妹リポジトリの CLI ワークフロースキル（create-commit / create-pr 等）や参照スキル（github-docs / anthropic-claude-code 等）を `npx skills add` で `.agents/skills/` に vendor し、`.claude/skills/` からシンボリックリンクしています（台帳は `skills-lock.json`）。これらは本リポジトリの配布対象ではありません。加えて `.claude/skills/` には本リポジトリ専用の管理スキル（create-skill / update-skill / create-agent）を実ディレクトリとして置いており、これも配布対象ではありません。vercel-labs/skills CLI は `skills/` に加えて `.claude/skills/` なども走査します。vendored スキルは、symlink を辿らないことと `skills-lock.json` による除外により、`--list` にも `--all` にも出ません。管理スキル 3 件は frontmatter の `metadata.internal: "true"` により、既定の一覧と `--all` から外しています（名指しの `--skill` か `INSTALL_INTERNAL_SKILLS=1` では表示されます）。結果として、`--list` に出るのは `skills/` 配下のスキルだけになります（2026-11-15 確認、skills CLI 1.8.1）。開発用スキルを使いたい場合は、配布元の Fandhe-AI/agent-cli-skills / agent-reference-skills から導入してください。Agents・Rules・その他ディレクトリツリーは [CLAUDE.md](./CLAUDE.md) の要約と、ファイル単位の [docs/repo-structure/](./docs/repo-structure/) を参照してください（構成ツリーは CLAUDE.md と docs/ に一本化し、本 README には置きません）。

## スキル一覧

### セットアップ

| スキル | 説明 |
|--------|------|
| **init-claude-specialist** | 導入済みスペシャリスト skill を検出し、1 agent 1 skill で専用 sub-agent・委譲 rule を生成する |

### スペシャリスト

| スキル | 説明 |
|--------|------|
| **designer-apple** | Apple 流プロダクトデザイン相談役。説明不要の UI・HIG・Liquid Glass・Jony Ive 等の考え方でデザインをレビュー・サイト/スライド等を制作 |
| **designer-typography** | タイポグラファー・エディトリアルデザイナー。和文組版（JLREQ・約物・禁則）・グリッド・行長行送り・Web の本文組版・資料/ポスター/マニュアルの文字組を相談 |
| **designer-brand** | ブランドデザイナー・アートディレクター。ロゴ・CI 刷新・ブランドガイドライン・小サイズ単色対応・ブランドの見た目統一を相談 |
| **designer-ux-research** | UX リサーチャー（ユーザビリティ検証・情報設計）。ユーザビリティテスト・ヒューリスティック評価・インタビュー・カードソート・ツリーテスト・SUS を相談 |
| **designer-industrial** | インダストリアルデザイナー（物理製品）。形・CMF（色・素材・仕上げ）・射出成形の抜き勾配・人間工学・使用誤り・修理しやすさを相談 |
| **designer-material** | デザインシステム設計者（Material Design）。Material 3・Android/Compose・デザイントークン（DTCG）・コンポーネント仕様・ガバナンスを相談 |
| **designer-dataviz** | データビジュアライゼーションデザイナー（統計グラフ・図表）。グラフの種類選定・軸と色・二軸・0 起点・色覚多様性・不確実性・sparkline・コロプレスを相談 |
| **designer-web** | Web デザイナー（見た目の方向性）。方向性を言葉で決めてから作る・既定の見た目の点検・色と書体・構図・写真と質感・傾向（コラージュ・手触り・静かな Web）・年配の利用者の観点・AI っぽい見た目の作り直しを相談 |
| **designer-creative-coding** | クリエイティブデベロッパー。WebGL・Three.js・シェーダー・粒子・ジェネラティブ・スクロールで進む 3D・性能予算・WebGL が無いときと動きを減らす設定の代替表示を相談 |
| **designer-interaction** | インタラクションデザイナー・デザインエンジニア。操作感・マイクロインタラクション・ページ遷移・スクロール演出・ローディングの見せ方・アニメーションの長さ・AI の応答画面・楽観的更新・prefers-reduced-motion を相談 |
| **designer-admin** | 管理画面のデザイナー（業務画面・社内ツール）。一覧表・詳細画面の情報の取捨選択・状態の印・表の中の小さな図・絞り込みと一括操作・空とエラー・密度・OSS の管理画面キットの既定値の点検を相談 |
| **designer-ux-writing** | UX ライティング・コンテンツデザイナー（画面の文言と、製品のメール・ヘルプの個々の文言）。ボタン・エラー・確認・通知の文言・用語集・ボイスとトーン・国内の表記と敬語・やさしい日本語・翻訳を前提にした文字列・騙しの文言を書かない判断を相談 |
| **designer-accessibility** | アクセシビリティの専門家。WCAG 2.2・JIS X 8341-3 の達成基準での監査・スクリーンリーダーとキーボードでの確かめ方・ARIA と部品のキー操作の型・時間制限と状態の通知・認知の負担・ウェブアクセシビリティ方針と試験結果の公開・合理的配慮の位置づけを相談 |
| **engineer-architecture** | ソフトウェアアーキテクト。モジュールの境界・モノリスかサービス分割か・品質特性のトレードオフ・ADR・C4・段階的な移行を相談 |
| **engineer-infrastructure** | SRE・プラットフォームエンジニア。SLO と error budget・可観測性と警報・障害対応と事後検証（責めない振り返り）・公開の安全・容量と費用・IaC を相談 |
| **engineer-security** | アプリケーションセキュリティの専門家（防御側）。脅威モデリング・STRIDE・設計の原則・認証・セッション・認可・秘密情報・入力と出力・依存とサプライチェーン・ログと検知・指摘の直す順番・脆弱性の開示と国内の届け出窓口・プライバシーの設計面を相談 |
| **editorial-writer** | ライター（読み物と技術文書）。読者と目的の決め方・結論を先に置く構成・段落と文・文書の種類（解説・手順・参照・提案・報告）の使い分け・自分の原稿の推敲・基本の表記を相談 |
| **editorial-editor** | 編集者（他人の原稿・連載・媒体）。他人の原稿への指摘・提案・判断の区別・構成の組み替えの提案・書き手に戻す文面・連載の通し・媒体の表記の決め方を相談 |
| **editorial-proofreader** | 校正・校閲者。原稿・拠り所との突き合わせ・誤字脱字と表記ゆれ・誤りの指摘と疑問の区別・事実と整合の疑問出し・確認の記録・機械の検査（textlint 等）の範囲を相談 |
| **product-manager** | プロダクトマネージャー。何から作るかの優先順位・この機能は作るべきかの判断・問題と解決策の区別・成果指標・作らない判断・PRD・OKR・プロダクトディスカバリーを相談 |

今後も追加予定です。新規スペシャリスト skill の著作は `.claude/rules/specialist-authoring.md` の規約と `skills/init-claude-specialist/sample/specialist-skill-example.md`（見本）を参照してください。

## 関連リポジトリ

このリポジトリはスペシャリスト skill 集の本体です。関連リポジトリは以下の通りです。

- **[Fandhe-AI/agent-cli-skills](https://github.com/Fandhe-AI/agent-cli-skills)** — CLI 開発ワークフロースキル集（コミット・PR・Issue・レビュー等）
- **[Fandhe-AI/agent-reference-skills](https://github.com/Fandhe-AI/agent-reference-skills)** — 公式ドキュメント参照スキル（GitHub CLI・Claude Code 拡張等）
- **[Fandhe-AI/agent-util-skills](https://github.com/Fandhe-AI/agent-util-skills)** — ユーティリティスキル集（HTML レポート生成・Firebase Hosting デプロイ等）
- **[Fandhe-AI/template-skills](https://github.com/Fandhe-AI/template-skills)** — 新規スキル配布リポの雛形。`gh repo create <org>/<name> --template Fandhe-AI/template-skills` で作成可能

Agents・Rules・ディレクトリツリーは [CLAUDE.md](./CLAUDE.md) と [docs/repo-structure/](./docs/repo-structure/) を参照してください。

## 特徴

- **1 agent 1 skill による main 消費削減** — 導入済みスペシャリスト skill ごとに専用 sub-agent を生成し、専門質問は sub-agent に委譲することで main の token 消費を抑える
- **誠実性の原則** — 全スペシャリスト skill は「skill に無い事実は推測と明示する」「個別の非公開データに基づく断定はできない」旨を必ず含む
- **Conventional Commits 準拠** — コミット・PR タイトルは `type(scope): subject` 形式を徹底
- **セキュリティファースト** — コミット・PR 作成・レビューの各段階で OWASP Top 10・ハードコードされた秘密情報等のセキュリティチェックを実施
- **完了ゲート** — 副作用を伴う作業は証拠（テスト出力・終了コード等）に基づく5段階完了ゲートを経てから完了を宣言
- **日本語対応** — 全スキルの出力・レポートは日本語
