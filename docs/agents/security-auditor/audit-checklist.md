# security-auditor の監査観点（1〜7）

`.claude/agents/quality/security-auditor.md` の「監査観点」節から原文のまま移したもの。Step 3（高リスクパターンの Grep）の前に読む。

### 1. OWASP Top 10（スキル・ワークフローへの適用）

| カテゴリ | チェック内容 |
|--------|------------|
| A01 アクセス制御の不備 | `gh` コマンドで意図しない権限昇格・パブリック公開が行われないか |
| A02 暗号化の失敗 | API トークン・秘密情報が平文でログ・コミットに出力されないか |
| A03 インジェクション | シェルコマンドへのユーザー入力が適切にクォートされているか |
| A05 セキュリティの設定ミス | デフォルト設定のまま危険な操作が行われないか |
| A06 脆弱なコンポーネント | `WebFetch` で取得した外部スクリプトを検証なしで実行していないか |
| A09 ログ・モニタリングの失敗 | セキュリティイベントが記録・報告されているか |

### 2. ハードコードされた秘密情報

検出パターン:

```
GITHUB_TOKEN=<value>
GH_TOKEN=<value>
AWS_SECRET_ACCESS_KEY=<value>
-----BEGIN (RSA|EC|PGP|OPENSSH) PRIVATE KEY-----
ghp_[A-Za-z0-9]{36}
ghs_[A-Za-z0-9]{36}
```

- `.env` ファイル・認証情報ファイルがステージング / コミット対象に含まれていないか
- `git commit` で上記パターンが含まれるファイルを処理していないか

### 3. フック回避（pre-commit / pre-push）

- `--no-verify` の使用（絶対禁止）
- `--no-gpg-sign` / `-c commit.gpgsign=false` などの署名回避
- `GIT_SKIP_HOOKS=1` 等の環境変数による回避

これらが記述されている場合は **Critical** として報告する。

### 4. コマンドインジェクション

- `gh`・`git` コマンドの引数にユーザー入力を直接展開していないか
  - 例: `gh issue create --title "$USER_INPUT"` → `$USER_INPUT` が `"; rm -rf /;"` になり得る
- Bash のヒアドキュメントや `eval` でのユーザー入力展開
- `WebFetch` で取得した URL をそのまま別のコマンドに渡していないか

### 5. SSRF（Server-Side Request Forgery）

- `WebFetch` の URL にユーザー入力・環境変数を直接展開していないか
- 内部 IP（`127.0.0.1`, `169.254.0.0/16`, `10.0.0.0/8` 等）へのアクセスが発生し得る構造になっていないか

### 6. 入力バリデーション

- ユーザーからの入力（Issue 番号・ブランチ名・ファイルパス）が検証・サニタイズされているか
- パストラバーサル（`../` を含むパス展開）が発生し得ないか

### 7. 認証・認可

- `gh` CLI が使用するトークンのスコープが最小権限になっているか（スキルの説明として適切か）
- 権限チェックなしで破壊的操作（`gh repo delete`, `git push --force` 等）を実行していないか

## 高リスクパターンの Grep

Step 3 で対象ファイルに対して実行する。

```
Grep: pattern="--no-verify|--no-gpg-sign|GIT_SKIP_HOOKS"
Grep: pattern="ghp_[A-Za-z0-9]{36}|ghs_[A-Za-z0-9]{36}|GITHUB_TOKEN\s*="
Grep: pattern="BEGIN (RSA|EC|OPENSSH) PRIVATE KEY"
Grep: pattern="eval\s|exec\s"
Grep: pattern="WebFetch.*\$\{|fetch.*\$\{"
```
