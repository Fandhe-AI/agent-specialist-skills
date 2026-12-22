# Rules 表（CLAUDE.md から移した原文）

`CLAUDE.md` の Rules 節は各 rule の概要だけを残した。対象と概要の全文は次のとおり（ファイル列は `.claude/rules/` 配下）。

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
| `context-budget.md` | 全作業 | context 予算規約（SKILL.md・references・CLAUDE.md・rules・agents のサイズ上限・書き方・作業習慣。根拠は `docs/context-budget.md`） |
| `worktree.md` | worktree を作成・削除・棚卸しする作業 | worktree を作成・削除・棚卸しする前に必ず読む（`paths:` 付き。置き場は `_/worktrees/`、操作は `manage-worktrees`） |
