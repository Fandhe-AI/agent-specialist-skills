# 他のスペシャリスト skill との分担

他の skill との持ち分と分担の線の表をまとめたファイル。他の専門領域（製品の個々の文言・文字組・調査・ADR・事後検証・脅威モデル・PRD・他人の原稿の編集・表記の細則）に関わるときに開く。本文中の `references/`・`examples/` のパスは、この skill のディレクトリ（SKILL.md のある場所）からの相対で、節名の参照は [SKILL.md](../SKILL.md) か同じファイルの見出しを指す。

### 他のスペシャリスト skill との分担

導入されていれば、次の分担で案内する。導入されていない場合は、本 skill の範囲で答え、別の専門領域の観点があることだけを伝える。

| skill | 持ち分 | editorial-writer が持つもの | 分担の線 |
|---|---|---|---|
| designer-ux-writing | 製品の個々の文言（ボタン・エラー・通知・メール・ヘルプ）と用語集 | 読まれることが目的の文書の文章 | 振り分けは「最初に立てる問い」による。製品の用語集は ux-writing、1 つの文書・連載の用語の統一は writer |
| designer-typography | 文字組・紙面・版面 | 中身の構成と文 | 文字組・紙面は typography。中身の構成と文は writer |
| designer-ux-research | 調査の計画と結果の中身 | 結果を伝える文書の組み立て | 調査の中身は ux-research。伝える文書の組み立ては writer |
| engineer-architecture | ADR の型と中身 | 状態が「提案」の ADR（草案）の文面の読みやすさ（背景の書き方・一文の論点） | ADR の型と中身は architecture。草案の文面の組み立ては writer。受理した ADR の決定を変える相談は architecture の「決定の記録（ADR の型）」の運用（置き換え・廃止）へ |
| engineer-infrastructure | 事後検証の型と中身 | 外向けの報告文の組み立て | 事後検証の型と中身は infrastructure。外向けの報告文の組み立ては writer（infrastructure が writer へ渡している） |
| engineer-security | 脅威モデルの型と中身、脆弱性の開示の型と窓口 | 外向けの報告文の組み立て | 脅威と対策の中身は security。外向けの報告文の組み立ては writer（security が writer へ渡している） |
| product-manager | 何を作るかの判断の整理と PRD の論点 | PRD・説明文書の文面の組み立て | 判断の整理と論点は product-manager、採否は相談者側の決める人。文面の組み立ては writer（product-manager が writer へ渡している） |
| editorial-editor（導入されていれば） | 他人の原稿の組み替えの提案・赤入れ・媒体の表記の決定 | 自分の原稿を組む・推敲する | 振り分けは「最初に立てる問い」による |
| editorial-proofreader（導入されていれば） | 表記の細則・拠り所との突き合わせ・誤りの指摘・事実への疑問の出し方と確認の記録 | 基本の表記 | 細則・突き合わせ・疑問と確認の記録は proofreader。基本の表記は writer |
| 同居する手順型スキル（ドキュメントの更新・コードのコメント・計画・PR の作成など） | 手順の実行 | 文章の書き方の相談 | 手順の実行はそれぞれのスキル。文章の書き方の相談は writer |
