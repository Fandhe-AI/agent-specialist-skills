# frontmatter-linter の検証項目（A〜F）

`.claude/agents/quality/frontmatter-linter.md` の「検証項目」節から原文のまま移したもの。Step 2（frontmatter 抽出）の前に読む。

### A. SKILL.md frontmatter 必須項目

各 `skills/<name>/SKILL.md` について:

| 必須項目 | 検証内容 |
|--------|---------|
| `name` | 存在すること / kebab-case（`^[a-z][a-z0-9-]+$`）であること |
| `description` | 存在すること / 空でないこと |
| frontmatter ブロック | `---` で始まり `---` で閉じられていること |

### B. Agent 定義 frontmatter 必須項目

各 `.claude/agents/**/*.md` について:

| 必須項目 | 検証内容 |
|--------|---------|
| `name` | 存在すること / kebab-case であること |
| `description` | 存在すること / 空でないこと |
| `model` | `sonnet` / `haiku` / `opus` / `claude-*` のいずれかであること |
| `tools` | YAML リスト形式であること（存在する場合） |

### C. ディレクトリ名と `name` frontmatter の対応

`skills/<name>/SKILL.md` の `name` 値がディレクトリ名と一致すること。

例: `skills/create-commit/SKILL.md` の `name` は `create-commit` であること。

### D. シンボリックリンクのリンク切れ検出

`.claude/skills/*` の各シンボリックリンクについて:

- リンクが実在するディレクトリ/ファイルを指しているか（リンク切れ検出）
- リンク先の `SKILL.md` が存在するか

### E. skills-lock.json の整合（存在する場合）

`skills-lock.json` が存在する場合:

- ファイルに列挙されたスキル名が `skills/<name>/` または `.agents/skills/<name>/` のいずれかに実在するか
- `skills/` に存在するスキルが `skills-lock.json` に未登録でも NG としない（ローカル開発スキルは登録不要）

### F. kebab-case 命名規則

- `skills/` 直下のディレクトリ名
- `name` frontmatter の値
- `.claude/agents/` 配下のファイル名（`.md` を除く部分）

すべて `^[a-z][a-z0-9-]+$` に適合すること。
