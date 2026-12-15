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

> ツリーの各行は 1〜2 行の要約に留める。ファイル単位の行は [docs/repo-structure/](./docs/repo-structure/)（`design-skills.md`・`engineer-editorial-pm-skills.md`・`dotclaude-tree.md`）に書き、ここへ戻さない（update-docs・docs-writer も同じ）。

```
skills/                               -- 配布するスキル本体（各ディレクトリに SKILL.md）。スペシャリスト skill 20 件 + init-claude-specialist
  init-claude-specialist/             -- 1 agent 1 skill のセットアップ。sample/ に agent・委譲 rule の雛形と skill 著作の見本
  designer-* / engineer-* / editorial-* / product-manager/
                                      -- スペシャリスト skill（一覧は下の Current Skills）。各 SKILL.md は概要と参照索引
    references/                       -- 主題別の参照。sources.md は索引（S 番号の範囲→ファイル）、台帳の本文は sources/<主題>.md。design-history.md は要点で、大きい時代別は design-history-eras.md（さらに大きければ同名ディレクトリ）
    examples/                         -- 制作例。本体は H2 の並びを保ち、大きい例だけコード断片・点検・仕様を同階層の別ファイルへ分ける（書式は .claude/rules/reference-template.md）
.agents/skills/                       -- vendored した開発用 CLI・参照スキル（27 件。skills-lock.json が台帳）
.claude/
  agents/{research,author,quality}/   -- サブエージェント 11 本（一覧は下の Sub-agents）
  rules/                              -- 規約（一覧は下の Rules）。paths: 無しのものだけが常時ロードされる
  skills/                             -- skills/ と .agents/skills/ への symlink + 実ディレクトリの管理スキル 3 件（create-skill・create-agent・update-skill）
  settings.json                       -- hooks 設定（SessionStart リマインダー）
  settings.local.json                 -- ローカル権限設定（git 管理対象外）
docs/                                 -- 常時ロードされない詳細（構成ツリー原文・rules の詳細・context 予算の根拠。索引は docs/README.md）
skills-lock.json                      -- vendored スキルの台帳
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

各 rule の対象と概要の全文は [docs/claude-md/rules-table.md](./docs/claude-md/rules-table.md)。`paths:` 無しの rule は常時ロードされ、サイズは `context-budget.md` の予算に収める。

| ファイル | 対象 | 概要 |
|---------|------|------|
| `delegation.md` | main | 調査・設計フェーズの委譲原則 |
| `delegation-impl.md` | main / author 系 Agent | 作成・編集フェーズの委譲マッピング |
| `skill-authoring.md` | skill-author / skill-reviewer | 汎用スキル著作フォーマット・品質基準 |
| `reference-template.md` | skill-author / skill-reviewer / create-skill / update-skill | 付属ファイル（references / examples / sample）の書式規約 |
| `specialist-authoring.md` | skill-author / init-claude-specialist | スペシャリスト skill 固有の著作規約（1 agent 1 skill・model/effort・誠実性） |
| `agent-authoring.md` | agent-author | エージェント著作フォーマット・品質基準 |
| `conventional-commits.md` | create-commit / create-pr 等 | Conventional Commits 詳細規約 |
| `security.md` | security-auditor / create-pr 等 | OWASP Top 10 セキュリティチェック基準 |
| `japanese-style.md` | 全 Agent | 日本語スタイルガイド |
| `description-style.md` | skill-author / agent-author / skill-reviewer | description 著作スタイル |
| `dotclaude-via-temp.md` | agent-author / rules-author | `.claude/` 操作時の一時ディレクトリルール |
| `verification.md` | 副作用を伴う全スキル・Agent | 完了ゲート（証拠なき完了宣言の禁止・5段階検証） |
| `debugging.md` | 実装系スキル / sub-investigator | 根本原因デバッグ |
| `code-comment-style.md` | 実装系スキル / 全 author Agent | コード内コメント・ドキュメンテーションコメント規約 |
| `github-actions.md` | `.github/workflows/` を変更する作業 / `skills/` の lockfile を変更する作業 | GitHub Actions のキャッシュ方針（保存は main への push だけ・ルートの lockfile だけをハッシュ） |
| `out-of-scope-tracking.md` | implement-issue / implement-issue-tree / implement-review / implement-review-pr / create-pr、実装・修正・レビューを行う全 Agent | 実装対象外の追跡規約（スコープ外事項を Issue で追跡し、現在の PR に混入させない） |
| `tool-neutral-skills.md` | `skills/` のスペシャリスト skill（`init-claude-specialist` は適用外） | 6 ツール中立の書き方（ツール固有名・置換変数・固有表記を本文に書かない） |
| `context-budget.md` | 全作業 | context 予算（SKILL.md・references・CLAUDE.md・rules・agents のサイズ上限。根拠は `docs/context-budget.md`） |

## Current Skills (21)

スキルの説明は 1 行の要点に留める（update-docs・docs-writer も同じ）。説明の全文は [docs/claude-md/current-skills.md](./docs/claude-md/current-skills.md)。

### セットアップ (1)

| スキル | 説明 |
|--------|------|
| init-claude-specialist | 導入済みスペシャリスト skill を検出し、1 agent 1 skill で専用 sub-agent・委譲 rule を生成する |

### スペシャリスト (20)

| スキル | 説明 |
|--------|------|
| designer-apple | Apple 流プロダクトデザイン相談役（HIG・Liquid Glass・説明不要の UI） |
| designer-typography | タイポグラファー・エディトリアルデザイナー（和文組版・グリッド・Web の本文組版） |
| designer-brand | ブランドデザイナー・アートディレクター（ロゴ・CI 刷新・ガイドライン） |
| designer-ux-research | UX リサーチャー（ユーザビリティ検証・情報設計・SUS） |
| designer-industrial | インダストリアルデザイナー（形・CMF・射出成形・人間工学・修理しやすさ） |
| designer-material | デザインシステム設計者（Material 3・デザイントークン・ガバナンス） |
| designer-dataviz | データビジュアライゼーションデザイナー（グラフの種類・軸と色・不確実性） |
| designer-web | Web デザイナー（見た目の方向性・色と書体・構図・傾向・AI っぽい見た目の作り直し） |
| designer-creative-coding | クリエイティブデベロッパー（WebGL・シェーダー・粒子・性能予算） |
| designer-interaction | インタラクションデザイナー（操作感・ページ遷移・スクロール演出・ローディング・reduced-motion） |
| designer-admin | 管理画面・業務画面のデザイナー（一覧・詳細・絞り込み・一括操作・密度） |
| designer-ux-writing | UX ライティング・コンテンツデザイナー（画面の文言・用語集・ボイスとトーン） |
| designer-accessibility | アクセシビリティの専門家（WCAG 2.2・JIS X 8341-3・支援技術での確かめ方） |
| engineer-architecture | ソフトウェアアーキテクト（境界・品質特性のトレードオフ・ADR・C4） |
| engineer-infrastructure | SRE・プラットフォームエンジニア（SLO・可観測性・障害対応・容量と費用） |
| engineer-security | アプリケーションセキュリティの専門家・防御側（脅威モデリング・認証認可・脆弱性の開示） |
| editorial-writer | ライター（読み物と技術文書の構成・推敲・基本の表記） |
| editorial-editor | 編集者（他人の原稿への指摘・提案・戻す文面・連載の通し） |
| editorial-proofreader | 校正・校閲者（突き合わせ・誤りの指摘と疑問の区別・確認の記録） |
| product-manager | プロダクトマネージャー（優先順位・作るかの判断・成果指標・OKR・作らない判断） |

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
