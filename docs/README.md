# docs/

常時ロードされない詳細資料の置き場。`CLAUDE.md`・`.claude/rules/`・`.claude/agents/` を短く保つため、長い原文・表・実測記録をここへ置く。単一ファイルは 30 KB 以内。

## CLAUDE.md から移したもの

| ファイル | 内容 |
|---------|------|
| [repo-structure/design-skills.md](./repo-structure/design-skills.md) | Repository Structure のツリー原文（`skills/` 前半: `init-claude-specialist` と `designer-*`） |
| [claude-md/adding.md](./claude-md/adding.md) | CLAUDE.md から移したスキル・Agent の追加手順 |
| [repo-structure/engineer-editorial-pm-skills.md](./repo-structure/engineer-editorial-pm-skills.md) | 同（`skills/` 後半: `engineer-*`・`editorial-*`・`product-manager`） |
| [repo-structure/dotclaude-tree.md](./repo-structure/dotclaude-tree.md) | 同（`.agents`・`.claude`・ルートのファイル） |
| [claude-md/rules-table.md](./claude-md/rules-table.md) | Rules 表の原文（対象と概要の全文） |
| [claude-md/current-skills.md](./claude-md/current-skills.md) | Current Skills の説明の全文 |

## rules から移したもの（`.claude/rules/security.md` の詳細）

| ファイル | 内容 |
|---------|------|
| [rules/security/owasp-table.md](./rules/security/owasp-table.md) | OWASP Top 10 観点の表 |
| [rules/security/secret-detection.md](./rules/security/secret-detection.md) | 秘密情報の検出コマンドと自己テスト |
| [rules/security/command-injection-examples.md](./rules/security/command-injection-examples.md) | コマンドインジェクションの悪い例・良い例 |
| [rules/security/ssrf-denylist.md](./rules/security/ssrf-denylist.md) | SSRF の禁止アドレス一覧 |

## rules から移したもの（`.claude/rules/verification.md` の詳細）

| ファイル | 内容 |
|---------|------|
| [rules/verification/completion-examples.md](./rules/verification/completion-examples.md) | 完了宣言の例と関連ルール |

## agents から移したもの（各 agent の本文が読む場面を指す）

| ファイル | 内容 |
|---------|------|
| [agents/skill-reviewer/checklist.md](./agents/skill-reviewer/checklist.md) | 検証観点 A〜H |
| [agents/skill-reviewer/report-format.md](./agents/skill-reviewer/report-format.md) | レポートフォーマット |
| [agents/security-auditor/audit-checklist.md](./agents/security-auditor/audit-checklist.md) | 監査観点 1〜7 |
| [agents/security-auditor/report-format.md](./agents/security-auditor/report-format.md) | レポートフォーマット |
| [agents/frontmatter-linter/checklist.md](./agents/frontmatter-linter/checklist.md) | 検証項目 A〜F |
| [agents/frontmatter-linter/report-format.md](./agents/frontmatter-linter/report-format.md) | レポートフォーマット |
| [agents/plan-verifier/report-format.md](./agents/plan-verifier/report-format.md) | レポートフォーマット |
| [agents/reference-researcher/report-format.md](./agents/reference-researcher/report-format.md) | 報告フォーマット |

## 新規

| ファイル | 内容 |
|---------|------|
| [context-budget.md](./context-budget.md) | context 予算規約（`.claude/rules/context-budget.md`）の根拠・実測・測り方 |
