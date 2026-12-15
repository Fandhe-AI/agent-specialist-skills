# context 予算の根拠と現状

`.claude/rules/context-budget.md`（常時ロードされる要点）の詳細。守る手段は規約と PR レビューで、CI チェックは足さない。KB は 1,000 バイト（`wc -c`）で数える。

## なぜ予算が要るか

スキルを起動すると SKILL.md が、セッションを始めると CLAUDE.md・`paths:` の無い rules が全文 context へ入る。委譲のたびに agent の本文も入る。読まれる量は書いた量に比例し、手順に不要な経緯・実測記録・長い表は毎回の token になる。

## 予算の一覧と実測（測定日 2026-12-16・origin/main 7192d73 起点）

SKILL.md と references の値は**分割前の値**（references の分割 PR #490〜#492 のマージ前）。マージ後に別途再測して更新する。

| 対象 | 予算 | 実測 |
|------|------|------|
| SKILL.md（21 本） | 上限 30 KB・目標 20 KB・500 行以下 | 最大 29,667 B（`product-manager`）・30 KB 超 0 本・20 KB 超 20 本・500 行超 0 本（分割前の値） |
| references の 1 ファイル | 30 KB 以内 | 2026-12-16 時点（分割前の値）で 177 本中 27 本が 30 KB 超（最大 324,161 B の `designer-admin/references/sources.md`）。分割済みの形は `.claude/rules/reference-template.md` |
| CLAUDE.md | 20 KB 以下 | 57,050 B → 17,357 B |
| `paths:` 無しの rules | 1 本 5 KB 以下・合計 30 KB 以下 | 点検前は 9 本・38,674 B（5 KB 超は `security.md` 9,683 B と `reference-template.md` 6,872 B）。点検後は本規約を含む 8 本・24,916 B（最大は `security.md` の 4,971 B） |
| `.claude/agents/**/*.md`（11 本） | 1 本 5 KB を目安 | 合計 70,961 B → 53,741 B。5 KB 超は 10 本 → 6 本（最大 5,719 B の `reference-researcher`）。残りの理由は下の「agents の残り」 |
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

5 KB を超える 6 本は、手順・禁止事項・報告書式のどれも削ると意味が落ちるため縮めていない: `reference-researcher`（許可ドメインと WebSearch の制約・6 手順）・`docs-writer`（差分同期の手順と変更禁止の範囲）・`skill-author`・`rules-author`・`agent-author`（作業手順と一時ディレクトリの規則）・`sub-investigator`（診断手順と報告書式）。報告書式の移設で 5 KB 以下にした agent は、書式を移した先を本文から指す。

## 作業時の習慣

- 巨大ファイルは全文を読まず、`grep -n '^#'` で見出しを出し、該当見出しの周辺だけを読む。
- 同じファイルを繰り返し読まない。必要な箇所は 1 回で読み切り、要点を計画に写す。
- 調査は subagent に委譲し、要約だけ受け取る。報告にログ全文を貼らない。
- 検証では出力全体と終了コードを確認する（大きい出力 — `gh`・`git log`・テストログ — はファイルに受けて読む）。絞るのは呼び出し元への報告だけで、完了ゲートは `.claude/rules/verification.md` に従う。
- 移設先を作るときは主題ごとにファイルを分ける。

## 測り方

```bash
# SKILL.md
wc -c skills/*/SKILL.md | sort -rn | head
# references の 30 KB 超（本数）
git ls-files 'skills/*/references/**' | tr '\n' '\0' | xargs -0 wc -c | grep -v ' total$' | awk '$1>30000' | wc -l
# CLAUDE.md・rules・agents
wc -c CLAUDE.md .claude/rules/*.md .claude/agents/*/*.md
```
