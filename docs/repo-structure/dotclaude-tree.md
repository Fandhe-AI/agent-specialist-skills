# リポジトリ構成の詳細（.agents・.claude・ルートのファイル）

`CLAUDE.md` の Repository Structure から移したツリーの原文（`skills/` 配下は [design-skills.md](./design-skills.md) と [engineer-editorial-pm-skills.md](./engineer-editorial-pm-skills.md)）。

```
.agents/
  skills/                             -- npx skills add で vendored した開発用 CLI・参照スキル（30 件。anthropic-claude-code, commitlint, github-docs, … ）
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
    context-budget.md                 -- context 予算規約（SKILL.md・references・CLAUDE.md・rules・agents のサイズ上限と作業習慣。詳細は docs/context-budget.md）
    worktree.md                       -- worktree 運用規約。worktree を作成・削除・棚卸しする前に必ず読む（`paths:` 付き。置き場は `_/worktrees/`、操作は `manage-worktrees`）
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
    anthropic-claude-code…            -- ../../.agents/skills/<name> への symlink（vendored スキル 30 件）
    create-agent/                     -- リポジトリ管理スキル（実ディレクトリ、sample/ に Agent 雛形・配布対象外）
    create-skill/                     -- リポジトリ管理スキル（実ディレクトリ、sample/ に SKILL 雛形・配布対象外）
    update-skill/                     -- リポジトリ管理スキル（実ディレクトリ、既存スキルの改訂 check / apply・配布対象外）
  settings.json                       -- hooks 設定（SessionStart リマインダー）
  settings.local.json                 -- ローカル権限設定（git 管理対象外）
docs/                                 -- 常時ロードされない詳細（構成ツリー原文・Rules 表・rules と agents の詳細・context 予算の根拠。索引は docs/README.md）
skills-lock.json                      -- vendored スキルの台帳（source: Fandhe-AI/agent-cli-skills・agent-reference-skills）
AGENTS.md                             -- レビュー観点集（ai-review が参照）
```
