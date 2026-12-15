# designer-admin 出典台帳: 密度・熟練者・文言・国内の表記

`sources.md` から主題別に分けた出典台帳の一部（S135〜S159 の 25 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 密度・熟練者

### S135 Cloudscape（AWS） foundation/visual-foundation/content-density

> Always set comfortable mode as default. Comfortable mode is the default density level of Cloudscape. Compact mode can hinder readability, overwhelm, and prolong content consumption.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://cloudscape.design/foundation/visual-foundation/content-density/
- URL（原稿）: https://cloudscape.design/foundation/visual-foundation/content-density/index.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 密度は既定を『ゆったり』にし、利用者が切り替えられるようにする。Polaris は管理画面を『既定で高密度』とし、立場が異なる。
- ライセンス: cloudscape.design の公開 Markdown（/llms.txt 経由）。文書サイトの利用条件は未確認（components リポジトリは Apache-2.0）。短い逐語引用に限る
- タグ: 密度

### S136 Carbon（IBM） style.mdx

> Extra small (xs) | 24 / 1.5 | | Small (sm) | 32 / 2 | | Medium (md) | 40 / 2.5 | | Large (lg) | 48 / 3 | | Extra large (xl) | 64 / 4

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.carbondesignsystem.com/building-blocks/core/components/data-table/specifications
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/pages/components/data-table/style.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 行の高さは 24 / 32 / 40 / 48 / 64 px の 5 段（rem 併記）。公開された密度の段階の数値の中でも具体的な例。
- ライセンス: carbon-website: Apache-2.0
- タグ: 表,密度,数値

### S137 PatternFly（Red Hat） table.md

> You use many visual indicators that are placed in columns, such as icons or charts.
>
> If your table needs more space for many rows or for rich graphical data, use default spacing.

- 媒体・日付: 公式文書（現行版）、取得 2026-11-16
- URL: https://www.patternfly.org/components/table/design-guidelines/
- URL（原稿）: https://raw.githubusercontent.com/patternfly/patternfly-org/73cec7b0348e1d49458c961896017340c55b7125/packages/documentation-site/patternfly-docs/content/components/table/table.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の列に印や図を置くなら標準間隔を使う、という条件。表の中の視覚化を認める立場（Cloudscape の『図は表に入れない』と食い違う）。
- ライセンス: patternfly-org: MIT
- タグ: 表,密度,視覚化

### S138 デジタル庁デザインシステムβ版「テーブル／データテーブル（使い方）」（密度と配置）

> DefaultおよびDenseが用意されています。扱うデータの量が多く、画面内にできるだけ多くの情報を表示したい場合にはDenseを選択できます。
> ただし、タッチインタフェースが想定される際には、Denseだと狭くて操作が難しい場合があることに留意してください。
> 縦方向は上寄せにしてください。
> 横方向は値によって左寄せまたは右寄せにしてください。通常は左寄せですが、数値や日付等の場合に右寄せとすることがあります。

- 媒体・日付: デジタル庁デザインシステムβ版 v2.18.2、ページ更新 2026-10-14
- URL: https://design.digital.go.jp/dads/components/table/usage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: デジタル庁デザインシステムの出典記載の規定（利用上の注意事項）に従い、出典を示して短く引用する。編集・加工はしない。
- 要旨: 行の高さに Default と Dense の 2 段を用意し、量が多いときは Dense を選べるとする一方、タッチ操作では狭すぎる点に注意を促す。縦は上寄せ、横は通常左寄せで数値や日付は右寄せ。数値は右揃えとするベイジ（S023）と近いが、日付も右揃えの候補に挙げる点が異なる。
- 使いどころ: 行密度の段階と文字揃え。数値と日付の揃え

### S139 ispec inc. のデザイナー・エンジニア「Table 選択動作の UI/UX 考察」（社内デザインシステムの検討）

> 多くのWebシステムでは、Table行全体をクリックできる仕様は少なく、特定の要素（タイトルやボタン）をクリックしてアクションを発生させる設計が一般的です。
> 一見、行全体がクリックできそうですが、実際にはそうではありません。この原因は、ハイライトの強調が誤解を生むことにあります。

- 媒体・日付: Zenn（ispec inc.）、2024-12-20
- URL: https://zenn.dev/ispec_inc/articles/b73ca84a34a26a
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Zenn の記事。短い引用にとどめる。
- 要旨: 行全体のクリックを許すか、タイトルやボタンだけを操作可能にするかを GitHub と Spotify の実例で検討した記録。行のホバーを強い色で強調すると押せると誤解されるので、控えめな濃淡にする、と結論づける。S020・S119 の流派差に対する第三の観点（ホバー強調の誤解）。
- 使いどころ: 行のホバー表現と押せる範囲

### S140 freee 株式会社のプロダクトデザイナー（登壇当時はプロダクトマネージャー）JaSST 新潟 2025 登壇資料「自分たちがターゲットになりにくい業務アプリケーションのユーザビリティを担保する取り組み」（企画時の要求）

> マウス操作なくテンキーで業務を完結できる
> 「手入力での記帳代行業務」が「既存ソフトと比較して遜色ない状態」でできる

- 媒体・日付: JaSST 新潟 2025 登壇資料、2025-09-12
- URL: https://jasst.jp/wp_download/jasst25niigata/report_2_jasst25Niigata.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 登壇資料（PDF、freee 株式会社の元プロダクトデザイナー、2025-09-12）。短い引用にとどめる。資料内の利用者の発言と書籍の引用は発表者本人の発言ではない。資料自体が「N＝1 の話として聞いてください」と前置きしている。
- 要旨: 会計事務所向けの記帳画面を作る企画時の要求として、既存の会計ソフトと遜色なく、マウスを使わずテンキーで完結できることが挙がっていた。紙の資料を見ながら打ち続ける熟練者が相手で、「操作できる」ではなく「同じ速さで打てる」が合格の基準になる事例。
- 使いどころ: 熟練者・高密度・キーボード操作の国内事例（N=1 の事例として）

### S141 freee 登壇資料（JaSST 新潟 2025）（インタラクションの要件）

> セル間のキーボード移動の順番とタイミング
> Enterでの確定、Tab移動、保存のタイミングは？
> マウスを使わない、キーボード操作を優先的なユースケースとしている

- 媒体・日付: JaSST 新潟 2025 登壇資料、2025-09-12
- URL: https://jasst.jp/wp_download/jasst25niigata/report_2_jasst25Niigata.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 登壇資料（PDF、freee 株式会社の元プロダクトデザイナー、2025-09-12）。短い引用にとどめる。資料内の利用者の発言と書籍の引用は発表者本人の発言ではない。資料自体が「N＝1 の話として聞いてください」と前置きしている。
- 要旨: 表のような入力画面では、セル間のキー移動の順番、Enter での確定、Tab での移動、保存のタイミングを要件として先に決める。静止画の Figma では伝えにくいため、実例マッピングで例を挙げて合意した、という進め方。
- 使いどころ: 表入力のキーボード仕様を要件に入れる進め方

### S142 Kate Kaplan（Nielsen Norman Group）

> Help users manage the choice, feature and function overload prevalent within complex applications by minimizing the appearance of clutter within the interface without reducing the capability of the application.

- 媒体・日付: NN/g「Design Guidelines for Complex Applications」, 2020-11-08
- URL: https://www.nngroup.com/articles/complex-application-design/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 機能を減らさずに見かけの散らかりを減らす（段階的開示）。指針 6。

### S143 Rachel Krause・Aurora Harley（Nielsen Norman Group）

> Accelerators should be additional, alternate ways to accomplish a task — something that expert users can take advantage of, but that others can ignore completely.

- 媒体・日付: NN/g「Accelerators Maximize Efficiency in User Interfaces」, 2024-10-18
- URL: https://www.nngroup.com/articles/ui-accelerators/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ショートカットは追加の近道であって、唯一の入口にしない。

### S144 Rachel Krause・Aurora Harley（Nielsen Norman Group）

> Not all actions within a system need an accelerator.

- 媒体・日付: NN/g「Accelerators Maximize Efficiency in User Interfaces」, 2024-10-18
- URL: https://www.nngroup.com/articles/ui-accelerators/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 近道は繰り返す作業にだけ。全部に付けない。

### S145 Kate Kaplan（Nielsen Norman Group）

> Complex applications — like those used in specialized domains such as healthcare, finance, or logistics — support nonlinear workflows, expert users, and high-stakes decisions.

- 媒体・日付: NN/g「UX Strategies for Complex-Application Design」, 2025-07-25
- URL: https://www.nngroup.com/articles/strategies-complex-application-design/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 業務画面の利用者像。非線形の作業・熟練者・取り返しのつかない判断。

### S146 Pencil & Paper（デザイン会社）

> Typically, row density gravitates around these pixel measures: Condensed: 40px Regular: 48px Relaxed: 56px

- 媒体・日付: Pencil & Paper「Data Table UX Patterns & Best Practices」（日付はページに明記なし）
- URL: https://www.pencilandpaper.io/articles/ux-pattern-analysis-enterprise-data-tables
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 行の高さの典型値（40・48・56px）。この会社の経験則であり規格ではない。

### S147 Matt Ström-Awn

> Interfaces are becoming less dense.

- 媒体・日付: 「UI Density」, 2024-05-20
- URL: https://matthewstrom.com/writing/ui-density/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 2000 年代と比べてソフトウェアが広がっていることへの観察。反動の議論の起点。

### S148 Matt Ström-Awn

> Visual density — our first, instinctual judgement of density — is unpredictable.

- 媒体・日付: 「UI Density」, 2024-05-20
- URL: https://matthewstrom.com/writing/ui-density/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見た目の密度の第一印象は当てにならない（同じ点の数でも並べ方で変わる）。密度を情報量で語る必要の根拠。

### S149 Matt Ström-Awn

> Every bit of ink on a graphic requires reason. And nearly always that reason should be that the ink presents new information.

- 媒体・日付: 「UI Density」, 2024-05-20
- URL: https://matthewstrom.com/writing/ui-density/
- 取得日: 2026-11-16
- 検証区分: B
- 備考: Tufte の言葉を Ström-Awn が引いたもの（原典 The Visual Display of Quantitative Information との照合なし）。

### S150 Matt Ström-Awn

> The audience matters, too: A bond trader at their 4-monitor desk will have a pretty high threshold; a 2nd grader reading a textbook will have a low one.

- 媒体・日付: 「UI Density」, 2024-05-20
- URL: https://matthewstrom.com/writing/ui-density/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 密度の上限は利用者で変わる。熟練の業務利用者は高密度に耐える。

### S151 Peter Hilton

> Increasing the information density enables human analysis, not only simplified conclusions.

- 媒体・日付: 「Increase UI information density」, 2026-05-12（ページ表示）
- URL: https://hilton.org.uk/blog/information-density
- 取得日: 2026-11-16
- 検証区分: C
- 備考: 密度は分析を可能にする、という Tufte 由来の擁護。個人の論評。（サイトは CC BY-NC-SA 4.0。短い引用にとどめる。）

### S152 Karri Saarinen ほか（Linear）

> We’ve adjusted the sidebar, tabs, headers, and panels to reduce visual noise, maintain visual alignment, and increase the hierarchy and density of navigation elements.

- 媒体・日付: Linear「How we redesigned the Linear UI (part II)」, 2024-03-28
- URL: https://linear.app/now/how-we-redesigned-the-linear-ui
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 業務ツールの刷新で、ノイズを減らしつつ密度を上げた例。

### S153 Linear チーム

> We tested a lot of options, from very condensed to more spacious configurations.

- 媒体・日付: Linear「How we redesigned the Linear UI (part II)」, 2024-03-28
- URL: https://linear.app/now/how-we-redesigned-the-linear-ui
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 密度は試して決める、という過程の一文。

### S154 Tim Boucher（Superhuman）

> With a command palette, you can build — and your users can discover — features that could never warrant a button or a dropdown.

- 媒体・日付: Superhuman blog「How to build a remarkable command palette」, 2019-03-19
- URL: https://blog.superhuman.com/how-to-build-a-remarkable-command-palette/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: コマンドパレットは画面を散らさずに機能を足せる。製品側の主張（自社の機能の宣伝を含む）。

### S155 Tim Boucher（Superhuman）

> With a command palette, keyboard shortcuts are easy to discover and explore.

- 媒体・日付: Superhuman blog「How to build a remarkable command palette」, 2019-03-19
- URL: https://blog.superhuman.com/how-to-build-a-remarkable-command-palette/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: パレットでショートカットを教える。NN/g のアクセラレーターの議論（S143）と対応。

### S156 Rain Noe（Core77 記者）

> The Bloomberg Terminal interface looks terrible, but it allows traders and other users to pretend you need to be experienced and knowledgeable to use it.

- 媒体・日付: 同上（S032）
- URL: https://core77.com/posts/24893/moneymaking-multi-monitor-mayhem-and-why-some-prefer-interface-design-that-sucks-24893
- 取得日: 2026-11-16
- 検証区分: C
- 備考: Core77 記者自身の論評（UX Magazine の引用ではない）。熟練を装える画面という推測で、実証ではない。

## 文言・国内の表記

### S157 デジタル庁デザインシステムβ版「日付ピッカー／カレンダー」（使い方）

> 一方で、特定可能な既知の日付を入力させる場面ではうまく機能しません。
> たとえば、生年月日、履歴書の経歴年月、クレジットカードの有効期限の入力のためには、直接入力のフィールドが有用です。
> 和暦に対応した日付ピッカーは、現時点でデジタル庁デザインシステムでは提供していません。（今後対応予定）
> プレースホルダーテキストは使用しません。

- 媒体・日付: デジタル庁デザインシステムβ版、ページ更新 2025-10-29
- URL: https://design.digital.go.jp/dads/components/date-picker/usage/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: デジタル庁デザインシステムの出典記載の規定（利用上の注意事項）に従い、出典を示して短く引用する。編集・加工はしない。
- 要旨: カレンダーは前後を見ながら選ぶ短い期間の入力（イベント日・宿泊期間）には向くが、生年月日のように既知の日付には向かず、直接入力にする。年フィールドが西暦であることと入力例をサポートテキストで示し、プレースホルダーは使わない。和暦のピッカーは当時未提供と明記しており、SmartHR（S277）が用意している点と差がある。
- 使いどころ: 日付入力の選び方。管理画面の絞り込み条件・登録フォームへの転用

### S158 ITmedia NEWS「住所入力の全角・半角問題はなぜなくならないのか」（グレープシティ社員の見解）

> 若生さんによれば、この傾向は特に業務システムの入力フォームに多いという。
> 「BtoCの場合、ユーザーに離脱されると商売にならないので問題意識が高い傾向があるが（そういった懸念のない）社員向け業務システムなどの入力フォームはユーザーに負担を強いる場合が多い」

- 媒体・日付: ITmedia NEWS（記者: 吉川大貴）、公開 2021-11-05・更新 2021-12-02
- URL: https://www.itmedia.co.jp/news/articles/2111/05/news079.html
- 取得日: 2026-11-16
- 検証区分: C
- 備考: ITmedia の記事。© ITmedia, Inc. 記事本文の転載はせず、1 から 3 文の引用にとどめる。署名記者による構成で、解説はベイジ（B2B SaaS・業務システムの UI/UX の制作会社）の知見。
- 要旨: 全角・半角の入力制約を、社員向けの業務システムが利用者に押し付けやすい構造の説明。発言者は入力補正ライブラリ（InputManJS）を売る会社の製品企画担当で、利益相反がある。区分 C（見解）として扱い、事実とはしない。
- 使いどころ: 全角・半角の入力補正を設計に入れる根拠（見解として）

### S159 Kate Kaplan（Nielsen Norman Group）

> Practitioners of complex apps often defer to legacy approaches or institutionalized power sources because they feel they cannot fight them, even when they are suboptimal.

- 媒体・日付: NN/g「Complex Application Design: A 5-Layer Framework」
- URL: https://www.nngroup.com/articles/complex-application-design-framework/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 業務画面の設計者が組織の旧来のやり方に従いがちだという観察。5 つの複雑さ（統合・情報・意図・環境・制度）の「制度」の節。日付はページから取っていない。
