---
description: context（トークン）を増やさない予算規約。SKILL.md・references・CLAUDE.md・rules・agents のサイズ上限と作業習慣。
---

# context 予算規約

スキル起動・新規セッションのたびに SKILL.md・CLAUDE.md・`paths:` 無しの rules が全文 context へ入り、委譲のたびに agent の本文が入る。増やさない。根拠・実測・測り方は `../../docs/context-budget.md`。KB は 1,000 バイト（`wc -c`）で数える。

| 対象 | 予算 |
|------|------|
| SKILL.md | 上限 30 KB・目標 20 KB・500 行以下。超えるときは概要と参照索引に絞り、本体は `references/` へ分ける |
| references の 1 ファイル | 30 KB 以内。主題別に分け、単一の巨大ファイル（`DETAIL.md` など）を作らない。出典台帳は `sources.md` を索引（5 KB 以下）にし、本文は `sources/<主題>.md` に置く（形式は `./reference-template.md`） |
| CLAUDE.md | 20 KB 以下。ツリーと表は 1〜2 行の要約にし、原文は `docs/` へ |
| `paths:` 無しの rules | 1 本 5 KB 以下・合計 30 KB 以下。特定パスの作業でしか要らない rule には `paths:` を付ける（`applies_to:` は読み込みを絞らない） |
| `.claude/agents/**/*.md` | 1 本 5 KB を目安。frontmatter の `name`・`description`・`model`・`tools` は予算のために変えない |
| `docs/` の 1 ファイル | 30 KB 以内。超えるなら主題で分ける |

## 書き方

- SKILL.md は索引（目的・探索手順・タスク→参照の表・使い分け）に徹し、詳細は `references/` に置く（書式は `./reference-template.md`）。
- 経緯・Issue/PR 番号つきの理由・実測記録・長い表・長いコード例は、CLAUDE.md・rules・agents に書かず `docs/` へ置く（経緯はコミット・PR 本文）。rules の詳細は `docs/rules/<rule 名>/` へ移し、規範文と見出しを残して 1 行で指す。
- agent は rules と重複する内容を書き写さず参照する。分割先を読む場面（「いつ読むか」）を本文に明記する。
- 移設先も主題ごとにファイルを分ける（巨大な移設先は元と同じ問題を再生産する）。

## 作業習慣

- 巨大ファイルは全文を読まず、見出し（`grep -n '^#'`）を出し、該当見出しの周辺だけを読む。同じファイルを繰り返し読まない。
- 調査は subagent に委譲し、報告は要点のみ（ログ全文を貼らない）。検証では出力全体と終了コードを確認する（大きい出力はファイルに受ける）。絞るのは呼び出し元への報告だけ（`./verification.md`）。

## 守り方

新しい CI チェックは追加しない。規約と PR レビューで守る。既存の超過は、そのファイルを触る PR で予算内へ寄せる。
