# designer-material 出典台帳: 未検証・伝聞と調査の限界

[sources.md](../sources.md) から分けた台帳の一部。区分 U の一覧と、調査の限界を置く。事実・引用として使わない項目を確かめるときに開く。

## 未検証・伝聞

事実・引用として使わない。よく流通する言説の警告として集める。

| 内容 | 状態 |
|---|---|
| Duarte の "It is a sufficiently advanced form of paper as to be indistinguishable from magic." | 検索結果の抜粋のみ（512 Pixels 経由の Verge 記事の引用とされる）。原文のページは取得できなかった（404）。Duarte の発言として使わない |
| Duarte の "Mobile as a concept is dead, mobile is over."、FORM 2014 での「insurrection」 | 検索結果の抜粋のみ。原典未取得 |
| Duarte の「アプリが iOS で非標準のアイコンを使うのは Google のブランドの一部」という発言 | Macworld の記者の言い換え（S47、区分 R）のみ。原典の日付・媒体は未確認 |
| デザイントークンの用語を Jina Anne と Jon Levine が 2014 年／2015 年に作った | 仕様自身が「Salesforce のデザインシステムチームが作り、名前は Jon と Jina に由来する」と書く（S69）が、年は書かない。S61 は 2015-10-13 に用語が使われていた証拠で、初出ではない。S65 は年を述べない |
| Google の Expressive の比較対象は「iOS のガイドラインに従った非 Expressive のデザイン」だった | 検索結果の要約が伝える二次報道。CHI ’26 の要旨（S39）は比較対象を「旧 Material」と書く。報道の主張は使わない |
| Expressive の研究ブログが「誤って公開され、いったん削除された」 | Gizmodo（S43）が「Google が先週 "accidentally" ブログ記事を公開した」と書くのみ。経緯の一次の説明は未取得 |
| Windows Phone 7 の発売日が 2010-10-21 | 個人の評論記事（UX Collective）の記述のみ。一次資料は未取得。Metro は MIX 2010（2010 年）で語られた、という記述は S87 で確認 |
| Windows 8 の発売年 | NN/g は「Metro と Windows 8 は 2011 年」と書く（S88）。Windows 8 の公開時期の一次資料は未取得。年を書かない |
| 「Bootstrap を使ったサイトはどれも同じ見た目」「Material を使ったサイトはどれも同じ見た目」という通説 | 通説の出典は見つかったが（S44・S45）、画一化の程度を測った調査は取得していない。ブログ・評論の意見の範囲 |
| Brad Frost の "design systems are a living product" 系の言い回しの帰属 | S52 のとおり Curtis の言葉を Frost が引いたもの。Frost の言葉として書かない |
| Material 初版が「flat design から進化した」 | S44 の記者の説明（C）のみ。Google 自身が述べた出典は取得していない |
| Material が 2014 年に「紙」から始まったという Google 公式の同時期の説明の逐語 | 2014 年当時の公式ページは Wayback の 2015-01-01 以降の保存コピーで確認（S01）。発表当日の基調講演の文言は未取得 |
| 「M3 の既定のダークテーマは #121212」 | 根拠なし。#121212 は M2 時代の推奨値（S13）。M3 の baseline のダークの colorSurface は neutral6 という指定（S18。6 を tone と読むのは本 skill の読み）で、16 進値は palette 次第で本台帳では未取得。M3 の既定値として書かない |

## 調査の限界

- 現行の公式サイト（m3.material.io・Fluent 2）は JavaScript 描画などで本文を取得できず、m3.material.io は Wayback の保存コピーでも本文が空だった。Material 3 の仕様値は GitHub の README と docs（Markdown の生ファイル）、Android Developers の文書で代替した。Fluent 2 は公式サイトが JavaScript 描画で本文を取得できず、原則・トークンの本文は未取得（S81 は GitHub の README）
- Material の 2014 年の発表（Google I/O）の一次記録は取得できていない。初版の仕様は 2015-01〜2016-01 の Wayback の保存コピー（S01〜S07・S08）で、2014 年当時の文面と同一とは限らない。Duarte の 2014 年の発言（基調講演・Verge・Wired・Fast Company のインタビュー）は取得していない
- Material You の最初の発表（2021-05-18）は Android Developers Blog の記事（S15）で確認した。M3 のガイドラインの公開時の公式文面は未取得
- Expressive の研究の本文（CHI ’26 論文の PDF・統計の詳細・Google のブログの全図）は未取得。要旨とブログの本文のみ。独立の追試は見つけていない
- Medium は取得できない（403）。Nathan Curtis の原典と Salesforce の記事は、再掲と Wayback で代替した。Fast Company・UX Collective・Android Police・Design Week は直接取得できず、Wayback または未取得
- GOV.UK のコンポーネントの現状・Carbon のガバナンス文書・Polaris の旧 React 版の扱いは、取得したページの範囲にとどまる。Carbon の「Product Development Lifecycle」と component checklist の本文は未読
- 採用の測り方は Sparkbox の調査（自己評価）と Dan Mall の意見（S59）のみ。採用率・貢献数などの指標の定義を述べた一次文書（Figma・Atlassian・GitHub Primer など）は未取得
- WCAG の数値（4.5:1・3:1・24×24 CSS px）は WCAG 2.2 の Understanding 文書による。WCAG 3 や APCA は扱っていない。Android の 48dp と WCAG の 24 CSS px は別の基準で、換算していない
- GitHub の README・docs は main/master ブランチの 2026-11-15 時点の内容で、随時変わる。文書の鮮度表示（material-web の reviewed: 2026-07-31）は参考値
- `oklch()`・`light-dark()`・`@supports` の対応状況は、MDN の表示（S96〜S99）の時点情報で、ブラウザーの版は照合していない。非対応のブラウザーでの描画は、実機では確かめていない（`examples/design-tokens-minimal.md` の検証は、`@supports` の条件を常に偽にした描画による）
- DESIGN.md の形式は、README と仕様の本文（S93・S94）を読んだ範囲である。形式を扱うツールは実行していない。ライト・ダークの切り替えを表す仕組みの記述は、取得した範囲に無かった
- 日本語の出典（日本のデザイン組織・日本語環境の Material 指針）は扱っていない。日本語（CJK）の型スケールの指針は取得していない

## 区分ごとの件数

| 区分 | 件数 |
|---|---|
| A | 87 |
| B | 5 |
| C | 5 |
| R | 5 |
| 合計 | 102 |

（S92 は欠番。出典の本文を取得できず、根拠として使えなかったため台帳から外した。）
