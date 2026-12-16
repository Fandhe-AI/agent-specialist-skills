# context 予算の根拠と現状

`.claude/rules/context-budget.md`（常時ロードされる要点）の詳細。守る手段は規約と PR レビューで、CI チェックは足さない。KB は 1,000 バイト（`wc -c`）で数える。

## なぜ予算が要るか

スキルを起動すると SKILL.md が、セッションを始めると CLAUDE.md・`paths:` の無い rules が全文 context へ入る。委譲のたびに agent の本文も入る。読まれる量は書いた量に比例し、手順に不要な経緯・実測記録・長い表は毎回の token になる。

## 予算の一覧と実測（測定日 2026-12-16・origin/main a557f57 起点）

references の分割 PR（#489〜#492）のマージ後の値。30 KB 超の references は 0 本で、一覧に載せるものは無い。

| 対象 | 予算 | 実測 |
|------|------|------|
| SKILL.md（21 本） | 上限 30 KB・目標 20 KB・500 行以下 | 最大 29,667 B（`product-manager`）・30 KB 超 0 本・20 KB 超 20 本・500 行超 0 本 |
| references の 1 ファイル | 30 KB 以内 | 384 本中 30 KB 超 0 本（最大 29,807 B の `designer-ux-writing/references/design-history.md`）。`sources.md` は最大 4,039 B の索引。分割前は 177 本中 27 本が 30 KB 超（最大 324,161 B）。形は `.claude/rules/reference-template.md` |
| CLAUDE.md | 20 KB 以下 | 57,050 B → 17,357 B |
| `paths:` 無しの rules | 1 本 5 KB 以下・合計 30 KB 以下 | 点検前は 9 本・38,674 B（5 KB 超は `security.md` 9,683 B と `reference-template.md` 6,872 B）。点検後は本規約を含む 8 本・24,916 B（最大は `security.md` の 4,971 B） |
| `.claude/agents/**/*.md`（11 本） | 1 本 5 KB を目安 | 合計 70,961 B → 59,444 B。5 KB 超は 10 本 → 8 本（最大 6,465 B の `docs-writer`）。残りの理由は下の「agents の残り」 |
| `docs/` の 1 ファイル | 30 KB 以内 | 最大 20,458 B（`repo-structure/design-skills.md`） |
| `.claude/skills/` の実ディレクトリの管理スキル 3 本 | SKILL.md 30 KB 以内 | `create-agent` 11,934 B・`create-skill` 16,221 B・`update-skill` 21,599 B（分割不要） |

`paths:` を付けて常時ロードから外した rules: `reference-template.md`（`skills/**`・`.claude/skills/**`）と `description-style.md`（`skills/**`・`.claude/skills/**`・`.claude/agents/**`）。どちらも著作時にしか要らない。`applies_to:` は読み込みを絞らないため、効くのは `paths:` だけ。

## 何をどこへ書くか

| 内容 | 置き場所 |
|------|----------|
| 探索手順・タスク→参照の表・使い分け | SKILL.md |
| 原典・出典から蒸留したページ | `references/<主題>.md`（出典台帳は `sources.md` が索引・`sources/<主題>.md` が本文） |
| CLAUDE.md の構成ツリー・表の原文 | `docs/repo-structure/`・`docs/claude-md/` |
| rules の詳細 | `docs/rules/<rule 名>/`（現在は `security/`） |
| agents の長い書式・観点表 | `docs/agents/<agent 名>/`（`report-format.md`・`checklist.md` など。agent 本文に「いつ読むか」を書く） |
| 経緯・Issue/PR 番号つきの理由 | コミット・PR 本文 |

## agents の残り

5 KB を超える 8 本は、禁止・許可・責務・判定基準・完了条件のどれを削っても意味が落ちるため縮めていない: `docs-writer`・`reference-researcher`・`agent-author`・`rules-author`・`skill-author`・`plan-verifier`・`sub-investigator`・`security-auditor`。縮めたのは、報告書式（`report-format.md`）と検証観点の表（`checklist.md`・`audit-checklist.md`）を `docs/agents/` へ原文のまま移した 5 本（`skill-reviewer`・`security-auditor`・`frontmatter-linter`・`plan-verifier`・`reference-researcher`）だけで、本文は移した先を「必ず Read する」場面とともに指す。5 KB は目安で、意味の保存を優先する。

## 作業時の習慣

規範は `.claude/rules/context-budget.md` の「作業習慣」に書いてある。ここは補足だけを置く。

- 必要な箇所は 1 回で読み切り、要点を計画に写す。
- 大きい出力（`gh`・`git log`・テストログなど）は一時ファイルに受けて読む。完了ゲートは `.claude/rules/verification.md` に従う。
- 移設先を作るときは主題ごとにファイルを分ける（巨大な移設先は元と同じ問題を再生産する）。SKILL.md は索引（目的・探索手順・タスク→参照の表・使い分け）に徹し、詳細は `references/` に置く。出典台帳の形は `.claude/rules/reference-template.md`。
- `applies_to:` は読み込みを絞らない。効くのは `paths:` だけ。

## 測り方

```bash
# SKILL.md
wc -c skills/*/SKILL.md | sort -rn | head
# references の 30 KB 超（本数）
git ls-files 'skills/*/references/**' | tr '\n' '\0' | xargs -0 wc -c | grep -v ' total$' | awk '$1>30000' | wc -l
# CLAUDE.md・rules・agents
wc -c CLAUDE.md .claude/rules/*.md .claude/agents/*/*.md
```
