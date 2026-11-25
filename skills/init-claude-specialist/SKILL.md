---
name: init-claude-specialist
description: >
  スペシャリスト skill（ゲームプロデューサー等の専門家ペルソナ）を 1 agent 1 skill 原則で
  sub-agent 化する初期セットアップ。「スペシャリスト セットアップして」「専門家エージェント整備して」
  「init-claude-specialist」「スペシャリスト agent 生やして」で使用。導入済み specialist skill を
  検出し `.claude/agents/specialists/<name>.md` を生成、委譲 rule と CLAUDE.md も同期する。
  新規スペシャリスト skill の著作は specialist-authoring.md を参照。
model: sonnet
user-invocable: true
argument-hint: "<対象リポジトリのパス（省略時はカレントディレクトリ）>"
---

# init-claude-specialist

対象リポジトリに導入済みのスペシャリスト skill（`specialist: true` を frontmatter に持つ
skill）を検出し、**1 agent 1 skill** 原則で専用 sub-agent を `.claude/agents/specialists/` に
生成する。ユーザーが専門領域の相談をしたとき、main が直接答えず該当 sub-agent を起動して
回答させることで main のトークン消費を抑える。

## 使い方

```
init-claude-specialist [対象リポジトリのパス]
```

パスを省略した場合はカレントディレクトリを対象とする。

## 前提条件

- 対象リポジトリで `git` が初期化済みであること
- スペシャリスト skill が `npx skills add Fandhe-AI/agent-specialist-skills` 等で
  `.claude/skills/` または `.agents/skills/` へ 1 件以上導入済みであること
  （0 件の場合は Step 2 で「導入済みスペシャリスト skill が無い」と報告して終了する）

## フロー

### Step 1: 前提確認

対象リポジトリのルートで実行する。`.claude/` の有無を確認し、無ければ最低限のディレクトリを
作成する。

```bash
cd <target-repo>
ls -d .claude 2>/dev/null || mkdir -p .claude/agents .claude/rules
mkdir -p .claude/agents/specialists
```

対象リポが `dotclaude-via-temp`（`.claude/` 配下を `_/dotclaude/` 経由で編集する）を採用している
場合は、Step 3・Step 4 の生成物をすべて `_/dotclaude/` 配下に作成してから `mv` で配置する
（「注意事項」節参照）。

### Step 2: 導入済みスペシャリスト skill の検出

`.claude/skills/` と `.agents/skills/` を走査し、`SKILL.md` の frontmatter に
`specialist: true` を持つスキルを列挙する。このリポ（`Fandhe-AI/agent-specialist-skills`）発の
スペシャリスト skill は全て `specialist: true` を宣言する規約であるため、この 1 キーで
判別できる。

```bash
for dir in .claude/skills .agents/skills; do
  [ -d "${dir}" ] || continue
  for skill_md in "${dir}"/*/SKILL.md; do
    [ -f "${skill_md}" ] || continue
    if awk 'NR==1{next} /^---[[:space:]]*$/{exit} /^specialist:[[:space:]]*true[[:space:]]*$/{found=1} END{exit !found}' "${skill_md}"; then
      echo "${skill_md}"
    fi
  done
done
```

生成する agent は skill 名ごとに 1 つで、読み込み先の `SKILL.md` パスも 1 つに固定する。
検出したパスを次の順で 1 件にまとめる。

1. **同じ実体の別名は統合する**: `.claude/skills/<name>` が `.agents/skills/<name>` への
   symlink の場合のように、同名でも `realpath` の解決先が同じなら 1 件とみなす。
   前提として `command -v realpath` で利用可否を確認する。使えない場合、または解決に失敗した
   候補がある場合は、代替手段で物理パスを求める。`cd -P` と `pwd -P` は親ディレクトリしか
   解決しないため、`SKILL.md` 自体が symlink の場合は `readlink` で末端まで辿ってから親を
   解決する（ファイル自身の symlink を残すと、同じ実体を別実体と誤認する）。末端まで解決して
   同一かを確認できなければ、対象パスを報告してその名前の生成を保留する（同じ実体かを
   確かめずに別々に生成も統合もしない）。統合後に `{{skill_path}}` に残すパスは固定の優先順で
   決める（`.claude/skills/<name>/SKILL.md` を先、無ければ `.agents/skills/<name>/SKILL.md`。
   実行のたびに結果が変わらないようにする）
2. **同名で実体が異なる場合は、既存 agent の選択を保持し、無ければ `.claude/skills/` を優先する**:
   既存の `.claude/agents/specialists/<name>.md` が埋め込む読み込み先が、今回の候補（実体が
   異なる各パス）のいずれかと一致し、その候補が今も有効（`SKILL.md` が存在する）なら、その
   選択を引き継ぐ（再実行のたびに `.claude/skills/` 側へ戻さない）。引き継げる選択が無い
   ときだけ `.claude/skills/<name>/SKILL.md` を読み込み先にする。採用しなかった側のパスと
   「同名で実体が異なる」旨を報告し、ユーザーが別の側を選んだ場合はそのパスで置き換える。
   別の版へ切り替えるのは、ユーザーが選んだとき、または引き継いだ候補が無効になったときだけとし、
   切り替えるときは確認する
3. 手順 2 の報告は競合した名前ごとに行う。報告なしに片方を黙って選ばない

検出結果が 0 件の場合は「導入済みスペシャリスト skill が無い。`npx skills add
Fandhe-AI/agent-specialist-skills` でスペシャリスト skill を導入してから再実行する」と報告して
終了する。

### Step 3: 1 agent 1 skill の sub-agent 生成

検出した各スキル `<name>` について `.claude/agents/specialists/<name>.md` を生成する。
テンプレートは `sample/specialist-agent-template.md` を使う。

frontmatter の決定方法:

| フィールド | 値 |
|-----------|-----|
| `name` | `<name>`（スキルディレクトリ名と一致） |
| `description` | skill の `description` をベースに「〜について相談したい・質問したい時に起動」を明記 |
| `model` | skill frontmatter の `specialist-model` があればその値、無ければ既定 `sonnet` |
| `effort` | skill frontmatter の `specialist-effort` があればその値、無ければ既定 `low` |
| `tools` | `Read, Glob, Grep, WebFetch, WebSearch`（読み取り専用。相談用途のため編集系ツールと `Skill` は付与しない。Skill の読み込みは副作用のある経路になり得るため、本文は `Read` で静的に読む） |

model/effort の既定値は**トークン消費抑制**を優先して低めに倒す。機械的・定型知識の Q&A が
中心のスペシャリスト skill は `specialist-model: haiku` を宣言してよい。経営・戦略判断が本質の
スペシャリスト skill のみ `specialist-model: opus` や `specialist-effort: medium`
以上を宣言する（判断基準の詳細は `.claude/rules/specialist-authoring.md`）。

本文には「起動されたらまず `Read` ツールで対応 skill の `SKILL.md`（生成時に Step 2 で検出した実パス
を埋め込む。例: `.claude/skills/<name>/SKILL.md`）を読み込み、そのペルソナ・知識体系に
従って回答する。回答は日本語・常体。skill に無い事実は推測と明示する」という骨子を記載する。

生成物に埋め込むパスは、持ち運べるようにプロジェクトルートからの相対パスのまま保持する
（単一 skill 用・複数 skill 用とも）。`Read` の `file_path` は絶対パスが必要なため、生成する
agent の本文には、起動時に対象プロジェクトのルートを基準に絶対パスへ解決してから読む旨を
書く。

埋め込む値は 2 つで、どちらも Step 2 で採用した `SKILL.md` から生成時に確定する。
生成する agent は `Bash` を持たず `readlink` / `realpath` を実行できないため、起動後に解決させない。

| 値 | 内容 |
|----|------|
| `{{skill_path}}` | Step 2 で採用した `SKILL.md` のパス（本文の読み込み先。symlink 越しでも `Read` で読める） |
| `{{skill_dir}}` | `SKILL.md` を末端まで解決した物理ディレクトリ（`references/` 等の相対リンクの基準。ファイル単位の symlink では解決先の親ディレクトリになる） |

`{{skill_dir}}` も `{{skill_path}}` と同じくプロジェクトルートからの相対パスで埋め込む。
複数 skill を束ねる場合は skill ごとに `{{skill_a_dir}}` のように値を持つ。

`{{skill_dir}}` は生成時のリンク先に固定される（`{{skill_path}}` は起動時に symlink をたどる）。
再導入で symlink のリンク先が変わると、本文は新しい版・`references/` は旧版を指すずれが生じる。
そのため、再実行時は `SKILL.md` を末端まで解決した物理ディレクトリを毎回求め直し、埋め込み済みの
`{{skill_dir}}` と異なれば Step 6 の再生成の対象にする（本文と資料が同じ版を指すようにする）。

#### 例外: 複数 skill を束ねる 1 agent

基本は 1 agent 1 skill だが、次の**両方**を満たす場合に限り、密接に関連する複数 skill を
1 agent にまとめてよい。

- 同一ドメインのスペシャリスト skill 同士である（例: `game-producer` と
  `game-monetization-analyst` はいずれもゲーム事業領域）
- ユーザーの相談が実務上ほぼ常に両方の知識を横断する（片方だけで完結する相談が稀）

この例外を適用する場合は、生成後に agent frontmatter・本文を**手動編集**し、本文に束ねる全
skill の読み込み手順を列挙する。自動生成では 1 agent 1 skill を崩さない（判断が要る例外は
自動化しない）。

### Step 4: 委譲 rule の生成

`sample/specialist-delegation-template.md` を対象リポの `.claude/rules/specialist-delegation.md`
に配置する。テンプレートのプレースホルダ表に、Step 3 で生成した agent 一覧
（subagent_type / 対応 skill / 相談領域）を埋め込む。

内容の骨子: 「ユーザーがスペシャリストの専門領域に該当する質問・相談をしたら、main が直接
回答せず該当 sub-agent（`subagent_type: <name>`）を起動して回答させる。独立した複数領域の
質問は同一メッセージ内で並列起動。main は回答の統合・報告のみ行う」。

### Step 5: CLAUDE.md への反映

対象リポの `CLAUDE.md` に「Specialist Agents」節を追記または更新する。既存の節がある場合は
表の中身のみ差し替える（節の位置・見出しレベルは変更しない）。

```markdown
## Specialist Agents

| subagent_type | model | effort | 対応 skill | 相談領域 |
|---------------|-------|--------|-----------|---------|
| <name>        | <model> | <effort> | <name>  | <一言説明> |
```

### Step 6: 検証

生成した agent ファイルの frontmatter を目視確認し、件数を報告する。

```bash
ls -la .claude/agents/specialists/
find .claude/agents/specialists -name '*.md' | wc -l
```

既存の agent ファイルを再生成で上書きする場合は、上書き前に `diff` で差分を提示し、
手動カスタマイズ済み（Step 3 の例外適用等）と判断される場合はユーザーに確認してから進める。
再生成の条件には、frontmatter の値と雛形の差に加え、既存 agent に埋め込まれた読み込み先
（`{{skill_path}}`・`{{skill_dir}}`）と今回 Step 2 が採用した値の差を含める（同名で別の版が
追加された場合などに、既存 agent が旧版を読み続けないようにするため）。

```bash
diff -u .claude/agents/specialists/<name>.md <生成予定の新内容> || true
```

## 検証

`.claude/rules/verification.md` の5段階ゲートに従い、以下で完了を確認する。

```bash
# Step 2 の統合後に採用した skill 名と、Step 3 で生成した agent を名前ごとに照合する
# （検出件数との一致は求めない。同名候補の統合で件数は減り、解決失敗で生成を保留した名前は
#  生成されない。例外で複数 skill を 1 agent に束ねた場合も agent 件数 < skill 件数になり得る。
#  採用した名前ごとに存在を確かめ、束ねた名前と保留した名前（理由つき）は別途報告して照合する）
for name in <採用した名前を空白区切りで列挙>; do
  if [ -f ".claude/agents/specialists/${name}.md" ]; then
    echo "ok: ${name}"
  else
    echo "missing: ${name}（束ねた・生成保留のどちらかに当たるか報告と照合する）"
  fi
done

# 生成した各 agent の frontmatter に name / description / model / effort / tools が揃っていること
for f in .claude/agents/specialists/*.md; do
  echo "== ${f} =="
  awk 'NR==1{next} /^---[[:space:]]*$/{exit} {print}' "${f}"
done

# CLAUDE.md に Specialist Agents 節が存在すること
grep -n '^## Specialist Agents$' CLAUDE.md; echo "exit=$?"
```

## 注意事項

- 対象リポが `dotclaude-via-temp` ルールを採用している場合、`.claude/agents/specialists/`・
  `.claude/rules/specialist-delegation.md` の作成・編集は直接書き込まず `_/dotclaude/` 経由で
  行い、完了後に `mv` で最終配置する（`rm -rf _/dotclaude` は禁止。空になった場合のみ
  `rmdir` で削除する）
- 再実行は冪等に保つ: 既存 agent は対応 skill の `description`/`specialist-model`/
  `specialist-effort` が更新されている場合、または生成済みの `tools` や skill の読み込み手順が
  最新の雛形と異なる場合に再生成する。手動カスタマイズ済み（例外束ね等）と
  判断される agent は上書き前に必ずユーザーへ確認する
- 生成した agent には編集系ツール（`Edit`・`Write`・`Bash`）を付与しない。相談用途であり
  副作用のある操作を行わせないため
- スペシャリスト skill 自体の新規作成は `specialist-skill-example.md`（見本）と
  `.claude/rules/specialist-authoring.md`（著作規約）を参照する。本スキルは既存スキルの
  agent 化のみを担う
- CLAUDE.md の他セクション（Overview・Repository Structure 等）は本スキルの対象外。
  それらの更新は `update-docs` を参照
