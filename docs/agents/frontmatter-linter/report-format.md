# frontmatter-linter のレポートフォーマット

`.claude/agents/quality/frontmatter-linter.md` の「レポートフォーマット」節から原文のまま移したもの。Step 6（レポート生成）の直前に読む。

```markdown
## Frontmatter Linter レポート

### 総合判定: ✅ ALL PASS / ⚠️ WARN / ❌ FAIL

---

### A. SKILL.md frontmatter 必須項目

| スキル名 | name 存在 | kebab-case | description 存在 | frontmatter 閉じ |
|--------|---------|-----------|----------------|----------------|
| create-commit | ✅ | ✅ | ✅ | ✅ |
| broken-skill  | ❌ | — | ✅ | ✅ |

### B. Agent frontmatter 必須項目

| Agent ファイル | name | kebab-case | description | model 値 | tools 形式 |
|-------------|------|-----------|------------|---------|----------|
| agents/quality/skill-reviewer.md | ✅ | ✅ | ✅ | ✅ sonnet | ✅ |

### C. ディレクトリ名 ↔ name 対応

| ディレクトリ名 | name 値 | 一致 |
|-------------|--------|-----|
| create-commit | create-commit | ✅ |
| create_issue  | create-issue  | ❌ 不一致 |

### D. シンボリックリンク（.claude/skills/*）

| リンク名 | リンク先 | 実在 |
|--------|--------|-----|
| create-commit | ../../skills/create-commit | ✅ |
| old-skill     | ../../skills/old-skill     | ❌ リンク切れ |

### E. skills-lock.json 整合

| スキル名 | lock に存在 | 実在場所 |
|--------|-----------|--------|
| create-commit | ✅ | skills/ |
| github-docs   | ✅ | .agents/skills/ |
| phantom-skill | ✅ | ❌ MISSING |

### F. kebab-case 命名

| 対象 | 値 | 適合 |
|----|---|-----|
| skills/Create_Commit/ | Create_Commit | ❌ |

### NG 一覧（要対応）

| # | 種別 | 対象 | 問題 | 修正方法 |
|---|------|------|------|--------|
| 1 | リンク切れ | `.claude/skills/old-skill` | リンク先が存在しない | `ln -s` で再作成または削除 |
| 2 | 名前不一致 | `skills/create_issue/SKILL.md` | ディレクトリ名 `create_issue` ≠ name `create-issue` | ディレクトリ名を kebab-case に変更 |
```
