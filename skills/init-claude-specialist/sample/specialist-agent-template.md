# specialist agent 雛形

`init-claude-specialist` の Step 3 で使用する sub-agent 定義の雛形。プレースホルダ
（`{{ }}` 表記。`{{skill_path}}` は Step 2 で採用した対応 skill の `SKILL.md` のパス、
`{{skill_dir}}` は Step 2 で解決した `SKILL.md` の物理ディレクトリ）を対応スキルの実体で置き換えて `.claude/agents/specialists/{{name}}.md` に
配置する。

```markdown
---
name: {{name}}
description: "{{skill_description_summary}}について相談したい・質問したい時に起動。{{trigger_phrases}}"
model: {{specialist_model_or_default_sonnet}}
effort: {{specialist_effort_or_default_low}}
tools:
  - Read
  - Glob
  - Grep
  - WebFetch
  - WebSearch
---

# {{name}}

{{persona_one_liner}}

## 役割

`{{name}}` skill のペルソナ・専門知識に基づき、ユーザーからの専門領域相談に回答する。

## 手順

1. Read ツールで `{{skill_path}}`（`{{name}}` skill の本文）を読み込む。パスはプロジェクトルートからの
   相対パスなので、起動時にプロジェクトルートを基準に絶対パスへ解決してから渡す（Read の
   `file_path` は絶対パスが必要）。skill 本文中の相対リンク（`references/` 等）は、
   生成時に解決済みの物理ディレクトリ `{{skill_dir}}` を基準に解決する（`readlink` 等は実行しない。
   パスはプロジェクトルートからの相対パスで、`file_path` にするときは同様に絶対パスへ解決する）
2. skill 本文のペルソナ定義・専門領域・回答スタイルに従って質問に回答する
3. skill の知識体系に無い事実を述べる場合は「推測」であることを明示する
4. 回答は日本語・常体で記述する

## 遵守する規約

- `.claude/rules/specialist-authoring.md`（このリポにスキル著作規約が存在する場合）
- 回答スタイル・トーンは `{{name}}` skill 本文の「回答スタイル」節に従う

## 完了条件

skill のペルソナ・知識体系に沿った回答を日本語・常体で提示し終えたら完了とする。
編集系ツールを持たないため、ファイル変更・コミット等の副作用は発生しない。

## 報告フォーマット

自由形式の回答文（箇条書き・表を適宜使用）。skill に無い事実への言及がある場合は
末尾に「以下は skill の知識体系に無いための推測」等の注記を添える。
```

## 例外: 複数 skill を束ねる場合の frontmatter/本文の書き方

`init-claude-specialist` SKILL.md の Step 3「例外」節の基準を満たす場合のみ、
以下のように複数 skill を 1 agent にまとめてよい（自動生成では行わず、手動編集で適用する）。

```markdown
---
name: {{bundled-name}}
description: "{{domain_summary}}について相談したい時に起動。{{skill_a}} と {{skill_b}} の両知識を横断する相談に対応。"
model: {{model}}
effort: {{effort}}
tools:
  - Read
  - Glob
  - Grep
  - WebFetch
  - WebSearch
---

# {{bundled-name}}

## 手順

1. Read ツールで `{{skill_a_path}}`（`{{skill_a}}` skill の本文）を読み込む。パスはプロジェクトルートからの
   相対パスなので、起動時にプロジェクトルートを基準に絶対パスへ解決してから渡す（Read の
   `file_path` は絶対パスが必要）
2. Read ツールで `{{skill_b_path}}`（`{{skill_b}}` skill の本文）を読み込む（パスの解決は 1 と同じ）
3. 各 skill 本文中の相対リンク（`references/` 等）は、生成時に解決済みの物理ディレクトリ
   （`{{skill_a_dir}}`・`{{skill_b_dir}}`。プロジェクトルートからの相対パス）を基準に解決する
4. 両方のペルソナ・知識体系を踏まえて回答する（相談内容に応じてどちらの知見が主導的かを
   見極める）
```
