# designer-admin 出典台帳: OSS・ライブラリの既定値（2）・批判

`sources.md` から主題別に分けた出典台帳の一部（S222〜S249 の 28 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## OSS・ライブラリの既定値（続き）

### S222 Tabler 文書: badge に『文字なしの点（状態の印）』がある

> desc: Small dot with no text, for a status marker

- 媒体・日付: tabler/tabler の原稿（コミット日 2026-11-14）
- URL: https://docs.tabler.io/ui/components/badge
- URL（原稿）: https://raw.githubusercontent.com/tabler/tabler/46bd1d781a964202dc9be180da866f1feed3ccf5/docs/content/ui/components/badge.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: badge に『文字なしの点』の型がある（状態の印）。文字を併記するかは利用者次第。
- 版: tabler/tabler@46bd1d7（既定ブランチ先頭）
- ライセンス: MIT

### S223 Tabler の AI エージェント向け skill（管理画面の作り方の指示）

> Before writing markup for a component, fetch its `.md` page and copy the example that is closest to the task.
> Put cards in `.row.row-deck.row-cards` so they align in height.
> Keep markup accessible: real `<button>` elements, labels on inputs, `aria-label` on icon-only buttons.
> They work as `bg-{color}`, `text-{color}`, `btn-{color}`, `badge bg-{color}`, `alert-{color}` and so on.

- 媒体・日付: tabler/tabler の原稿（コミット日 2026-11-14）
- URL: https://docs.tabler.io/llms.txt
- URL（原稿）: https://raw.githubusercontent.com/tabler/tabler/46bd1d781a964202dc9be180da866f1feed3ccf5/skills/tabler/SKILL.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Tabler 公式の AI 向け skill。『近い例をコピーせよ』『カードを row-cards で高さ揃え』など構造の指示が中心で、数字の揃え・状態の出し方・情報の取捨選択の指示はこの文書内に無い。（無いことは、取得した 104 行の本文を読んで確認）
- 版: tabler/tabler@46bd1d7（既定ブランチ先頭）
- ライセンス: MIT

### S224 Django admin ソース: 変更一覧の行の作り（日付は nowrap・真偽は画像）

> row_classes.append("nowrap")
> return format_html('<img src="{}" alt="{}">', icon_url, field_val)

- 媒体・日付: django/django の原稿（コミット日 2026-11-13）
- URL: https://docs.djangoproject.com/en/stable/ref/contrib/admin/
- URL（原稿）: https://raw.githubusercontent.com/django/django/f24f38c6b2825f15628c07bf2892f1664eed9361/django/contrib/admin/templatetags/admin_list.py
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 日付と外部キーは nowrap。真偽は画像（alt に True/False/None の文字）。数字用の class は付かない（changelists.css に右揃え 0 件）。
- 版: django/django@f24f38c（既定ブランチ先頭）
- ライセンス: BSD-3-Clause

### S225 Django admin ソース: 1 ページの件数の既定

> list_per_page = 100 list_max_show_all = 200
> actions_on_top = True

- 媒体・日付: django/django の原稿（コミット日 2026-11-13）
- URL: https://docs.djangoproject.com/en/stable/ref/contrib/admin/#django.contrib.admin.ModelAdmin.list_per_page
- URL（原稿）: https://raw.githubusercontent.com/django/django/f24f38c6b2825f15628c07bf2892f1664eed9361/django/contrib/admin/options.py
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 ページ 100 件・全件表示の上限 200・操作を表の上に置く、が既定。
- 版: django/django@f24f38c（既定ブランチ先頭）
- ライセンス: BSD-3-Clause

### S226 Django admin 文書: list_display の既定（`__str__` の 1 列）

> If you don't set ``list_display``, the admin site will display a single
> column that displays the ``__str__()`` representation of each object.

- 媒体・日付: django/django の原稿（コミット日 2026-11-13）
- URL: https://docs.djangoproject.com/en/stable/ref/contrib/admin/#django.contrib.admin.ModelAdmin.list_display
- URL（原稿）: https://raw.githubusercontent.com/django/django/f24f38c6b2825f15628c07bf2892f1664eed9361/docs/ref/contrib/admin/index.txt
- 取得日: 2026-11-16
- 検証区分: A
- 備考: list_display を設定しないと `__str__` の 1 列だけ。既定は『情報の取捨選択をしない』ではなく『1 列』で、列の選択は開発者の仕事。
- 版: django/django@f24f38c（既定ブランチ先頭）
- ライセンス: BSD-3-Clause

### S227 Filament 文書: 列の揃えと切り替えの既定

> ->alignStart() // This is the default alignment.
> By default, toggleable columns are visible.

- 媒体・日付: filamentphp/filament の原稿（コミット日 2026-11-15）
- URL: https://filamentphp.com/docs/tables/columns/overview
- URL（原稿）: https://raw.githubusercontent.com/filamentphp/filament/78c3035931ece552bb2448fe2cc3ff82e8d54e1c/packages/tables/docs/02-columns/01-overview.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 揃えは start（左）が既定。列の表示切替は toggleable() を付けた列だけ、既定は表示。
- 版: filamentphp/filament@78c3035（既定ブランチ先頭）
- ライセンス: MIT

### S228 Filament 文書: テキスト列は既定で装飾なし・numeric() は書式

> By default, text is quite plain and has no background color.
> you can use the `numeric()` method to format a column as a number

- 媒体・日付: filamentphp/filament の原稿（コミット日 2026-11-15）
- URL: https://filamentphp.com/docs/tables/columns/text
- URL（原稿）: https://raw.githubusercontent.com/filamentphp/filament/78c3035931ece552bb2448fe2cc3ff82e8d54e1c/packages/tables/docs/02-columns/02-text.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 状態のバッジは badge() で選ぶ。既定のテキスト列は装飾なし。numeric() は書式であって揃えではない（揃えは alignEnd）。
- 版: filamentphp/filament@78c3035（既定ブランチ先頭）
- ライセンス: MIT

### S229 Filament 文書: 表の既定の件数とモバイルの積み重ね

> The user can choose between 5, 10, 25, and 50 records per page.

- 媒体・日付: filamentphp/filament の原稿（コミット日 2026-11-15）
- URL: https://filamentphp.com/docs/tables/overview
- URL（原稿）: https://raw.githubusercontent.com/filamentphp/filament/78c3035931ece552bb2448fe2cc3ff82e8d54e1c/packages/tables/docs/01-overview.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 ページ 5/10/25/50 から選ぶ。
- 版: filamentphp/filament@78c3035（既定ブランチ先頭）
- ライセンス: MIT

### S230 Filament 文書: 狭い画面での表

> Traditional tables are notorious for having bad responsiveness.
> on mobile, the user is unable to see much information in a table row at once without scrolling
> Allow the user to scroll horizontally to see more table content
> you may choose to show and hide columns based on the responsive
> Use `stackedOnMobile()` to automatically stack all cells vertically on mobile without changing your column definitions
> Tables automatically scroll horizontally when they overflow anyway

- 媒体・日付: filamentphp/filament の原稿（コミット日 2026-11-15）
- URL: https://filamentphp.com/docs/tables/layout
- URL（原稿）: https://raw.githubusercontent.com/filamentphp/filament/78c3035931ece552bb2448fe2cc3ff82e8d54e1c/packages/tables/docs/05-layout.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 狭い画面は『横スクロール』『列の出し分け visibleFrom』『stackedOnMobile で縦に積む』の 3 通りを文書で提示。既定は横スクロール。
- 版: filamentphp/filament@78c3035（既定ブランチ先頭）
- ライセンス: MIT

### S231 Filament 文書: 詳細（Infolist）のラベルは既定で上、inlineLabel は選択

> Entries may have their labels displayed inline with the entry, rather than above it.

- 媒体・日付: filamentphp/filament の原稿（コミット日 2026-11-15）
- URL: https://filamentphp.com/docs/infolists/overview
- URL（原稿）: https://raw.githubusercontent.com/filamentphp/filament/78c3035931ece552bb2448fe2cc3ff82e8d54e1c/packages/infolists/docs/01-overview.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 詳細のラベルは既定でエントリーの上。横並び（inlineLabel）は選択。
- 版: filamentphp/filament@78c3035（既定ブランチ先頭）
- ライセンス: MIT

### S232 Filament 文書: 空の状態の見出しと説明

> ->emptyStateDescription('Once you write your first post, it will appear here.');

- 媒体・日付: filamentphp/filament の原稿（コミット日 2026-11-15）
- URL: https://filamentphp.com/docs/tables/empty-state
- URL（原稿）: https://raw.githubusercontent.com/filamentphp/filament/78c3035931ece552bb2448fe2cc3ff82e8d54e1c/packages/tables/docs/08-empty-state.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 0 件の見出し・説明の既定を文書が示す（利用者が文言を差し替える）。
- 版: filamentphp/filament@78c3035（既定ブランチ先頭）
- ライセンス: MIT

### S233 Tremor ソース: Table は左揃え・折り返さない・横スクロール

> className={cx("w-full overflow-auto whitespace-nowrap", className)}
> "border-b px-4 py-3.5 text-left text-sm font-semibold",

- 媒体・日付: tremorlabs/tremor の原稿（コミット日 2025-10-10）
- URL: https://tremor.so/
- URL（原稿）: https://raw.githubusercontent.com/tremorlabs/tremor/ca4d588f47820ff3d514d37fa4ee08a4222dec11/src/components/Table/Table.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Tremor Table は左揃え・折り返さず横スクロール。数字の右揃えは利用者が付ける。（この repo の最終コミットは 2025-10-10。）
- 版: tremorlabs/tremor@ca4d588（既定ブランチ先頭）
- ライセンス: Apache-2.0

### S234 dashboard-design（AI エージェント向け skill）: 1 画面 1 問い

> A dashboard answers **one question per screen at first glance**
> Done when each panel has been seen in each state.

- 媒体・日付: abdiraimov-otabek/dashboard-design-skill の原稿（コミット日 2026-11-09）
- URL: https://github.com/abdiraimov-otabek/dashboard-design-skill
- URL（原稿）: https://raw.githubusercontent.com/abdiraimov-otabek/dashboard-design-skill/463b8fdf62c640180ec1ba731f3616c2319bf68c/skills/dashboard-design/SKILL.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: AI 向け dashboard skill。『1 画面 1 問い』『全状態を見る』を要求。MIT。KPI・チャート・ランキング・日付範囲・状態に厚い。表は『Tables and recent activity』の節（S247）が短くある一方、並べ替え・密度・一括操作と詳細画面の章は components.md の見出し一覧に無い。
- 版: abdiraimov-otabek/dashboard-design-skill@463b8fd（既定ブランチ先頭）
- ライセンス: MIT

### S235 dashboard-design: ランキング行の作り（名前・値は右・表形式の数字）

> value (tabular, right)
> Colour is the sign, never the row's rank.

- 媒体・日付: abdiraimov-otabek/dashboard-design-skill の原稿（コミット日 2026-11-09）
- URL: https://github.com/abdiraimov-otabek/dashboard-design-skill
- URL（原稿）: https://raw.githubusercontent.com/abdiraimov-otabek/dashboard-design-skill/463b8fdf62c640180ec1ba731f3616c2319bf68c/skills/dashboard-design/references/components.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ランキングの行は『名前左・値は tabular で右・割合は薄く固定幅』。比較のための視覚化（3px のバー）を行の底に置く。
- 版: abdiraimov-otabek/dashboard-design-skill@463b8fd（既定ブランチ先頭）
- ライセンス: MIT

### S236 open-dashboard（AI エージェント向けの管理画面パターン集）: 共通の不変条件

> 6. **States**: every pattern handles loading (skeleton), empty, and error explicitly.
> header (title + status + actions: Edit/Delete)

- 媒体・日付: ahpxex/open-dashboard の原稿（コミット日 2026-06-29）
- URL: https://github.com/ahpxex/open-dashboard
- URL（原稿）: https://raw.githubusercontent.com/ahpxex/open-dashboard/aa9815f426e9520841c4aa15a341bfd9f866091f/PATTERNS.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: AI 向けの管理画面パターン集。不変条件はデータの流れ（URL に状態・server function・query key）が中心で、見た目の判断（数字の揃え・状態の色以外の表現・列の取捨選択）の不変条件は無い。詳細画面の型（見出しに状態と操作を置く）は書かれているが、同ファイルで見出し行が 🚧（build target）で、一覧表では ✅ と食い違う。
- 版: ahpxex/open-dashboard@aa9815f（既定ブランチ先頭）
- ライセンス: MIT

### S237 ui-ux-pro-max（AI エージェント向けデザイン skill）: 表の扱いは 1 行

> 71,Responsive,Table Handling,Web,Tables can overflow on mobile,Use horizontal scroll or card layout
> 91,Data Entry,Bulk Actions,Web,Editing one by one is tedious

- 媒体・日付: nextlevelbuilder/ui-ux-pro-max-skill の原稿（コミット日 2026-11-16）
- URL: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- URL（原稿）: https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/902bf616a0cc590d3f89f233f0c4e00072e549f0/.claude/skills/ui-ux-pro-max/data/ux-guidelines.csv
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 121 行のうち表に関する行は 1 つ（モバイルで横スクロールかカード化）。一括操作は 1 行。数字の桁・揃え・状態の出し方・密度の行は無い。--density フラグで密度の目安を切り替える仕組みはあるが、表には結びついていない（SKILL.md 151-154 行）。
- 版: nextlevelbuilder/ui-ux-pro-max-skill@902bf61（既定ブランチ先頭）
- ライセンス: MIT

### S238 MUI X ソース: 密度の係数（compact と comfortable）

> export const COMPACT_DENSITY_FACTOR = 0.7;
> export const COMFORTABLE_DENSITY_FACTOR = 1.3;

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/packages/x-data-grid/src/hooks/features/density/densitySelector.ts
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 密度は compact 0.7・comfortable 1.3 の係数で行高を変える（既定は standard）。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT

### S239 Django admin テンプレート: 一覧の見出しセルは th scope=col

> <th scope="col"{{ header.class_attrib }}>

- 媒体・日付: django/django の原稿（コミット日 2026-11-13）
- URL: https://docs.djangoproject.com/en/stable/ref/contrib/admin/
- URL（原稿）: https://raw.githubusercontent.com/django/django/f24f38c6b2825f15628c07bf2892f1664eed9361/django/contrib/admin/templates/admin/change_list_results.html
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の見出しセルは th scope=col。
- 版: django/django@f24f38c（既定ブランチ先頭）
- ライセンス: BSD-3-Clause

### S240 react-admin ソース: 読み込み中の Datagrid は Placeholder

> key={key} > <Placeholder /> </TableCell>

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/Datagrid.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/packages/ra-ui-materialui/src/list/datagrid/DatagridLoading.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 読み込み中は Placeholder を行に敷く。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S241 shadcn/ui ソース: dashboard-01 の表は useIsMobile と Drawer を取り込む

> import { useIsMobile } from "@/registry/new-york-v4/hooks/use-mobile"

- 媒体・日付: shadcn-ui/ui の原稿（コミット日 2026-11-13）
- URL: https://ui.shadcn.com/blocks
- URL（原稿）: https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/apps/v4/registry/new-york-v4/blocks/dashboard-01/components/data-table.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: useIsMobile と Drawer を取り込んでいる。狭い画面で行の詳細を Drawer にする作りと見られるが、分岐の本体は読んでいない（推測）。
- 版: shadcn-ui/ui@e62c943（既定ブランチ先頭）
- ライセンス: MIT

### S242 Tremor ソース: BarList の valueFormatter 既定は toString

> valueFormatter = (value) => value.toString(),

- 媒体・日付: tremorlabs/tremor の原稿（コミット日 2025-10-10）
- URL: https://tremor.so/
- URL（原稿）: https://raw.githubusercontent.com/tremorlabs/tremor/ca4d588f47820ff3d514d37fa4ee08a4222dec11/src/components/BarList/BarList.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: BarList の値の書式は既定で toString。桁区切りは利用者が valueFormatter で付ける。
- 版: tremorlabs/tremor@ca4d588（既定ブランチ先頭）
- ライセンス: Apache-2.0

### S243 MUI X 文書: 列の表示の既定は全列表示

> By default, all the columns are visible.

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/column-visibility/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/docs/data/data-grid/column-visibility/column-visibility.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 列の表示切替は用意されているが、既定は全列表示。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT

### S244 react-admin ソース: DateField は Intl.DateTimeFormat を使う

> Uses Intl.DateTimeFormat() if available, passing the locales and options props as arguments.

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/DateField.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/packages/ra-ui-materialui/src/field/DateField.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 日付は Intl の書式を 1 つ使う。相対時刻の表示は既定では出ない（この部品の範囲）。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S245 Filament ソース: numeric()・money() の列は tabular-nums（CSS）

> Numeric and money columns use tabular figures, so digits line up down the column.
> @apply tabular-nums;

- 媒体・日付: filamentphp/filament の原稿（コミット日 2026-11-15）
- URL: https://filamentphp.com/docs/tables/columns/text
- URL（原稿）: https://raw.githubusercontent.com/filamentphp/filament/78c3035931ece552bb2448fe2cc3ff82e8d54e1c/packages/tables/resources/css/columns/text.css
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Filament は numeric・money の列に tabular-nums を CSS で当てる（桁そろえが既定で入る数少ない例）。揃え（右）は別途 alignEnd が必要（S227）。
- 版: filamentphp/filament@78c3035（既定ブランチ先頭）
- ライセンス: MIT

### S246 react-admin 文書: ListGuesser はデータから列を推測する

> It then analyzes the response, and guesses the fields it should use to display a basic `<DataTable>` with the data.

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/ListGuesser.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/docs/ListGuesser.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: react-admin の ListGuesser はデータから列を推測する。取捨選択を機械任せにする既定の例（『エンジニア的に全部並べる』の典型。推測の範囲は文書の1文のみ確認）。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S247 dashboard-design: 『Tables and recent activity』の節（右揃えの金額・状態チップ・狭い画面で畳む）

> Hairline row separators, muted date column, right-aligned amounts, small source chips with favicons.
> On phones drop the avatar and the chip and fold their facts into the muted
> **Empty**: never an all-clear ("nothing urgent today") on an account with no data; no data is not good news.

- 媒体・日付: abdiraimov-otabek/dashboard-design-skill の原稿（コミット日 2026-11-09）
- URL: https://github.com/abdiraimov-otabek/dashboard-design-skill
- URL（原稿）: https://raw.githubusercontent.com/abdiraimov-otabek/dashboard-design-skill/463b8fdf62c640180ec1ba731f3616c2319bf68c/skills/dashboard-design/references/components.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: AI 向け skill の表の節。右揃えの金額・状態チップ・狭い画面で畳む指示があり、Tabler skill より表の視覚判断が具体的。ただし並べ替え・密度・一括操作の記述は無い。空の状態で『データ無し＝安心』にしない指示あり。
- 版: abdiraimov-otabek/dashboard-design-skill@463b8fd（既定ブランチ先頭）
- ライセンス: MIT

### S248 ui-ux-pro-max: バッジとチップの行（状態の意味）

> 114,Content,Compact Label Semantics,All,Badges communicate state while chips or tags represent values or actions

- 媒体・日付: nextlevelbuilder/ui-ux-pro-max-skill の原稿（コミット日 2026-11-16）
- URL: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- URL（原稿）: https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/902bf616a0cc590d3f89f233f0c4e00072e549f0/.claude/skills/ui-ux-pro-max/data/ux-guidelines.csv
- 取得日: 2026-11-16
- 検証区分: A
- 備考: badge は状態、chip は値や操作、という意味の区別を指示する行。表への適用は書かれていない。
- 版: nextlevelbuilder/ui-ux-pro-max-skill@902bf61（既定ブランチ先頭）
- ライセンス: MIT

## 批判

### S249 Rachel Krause（Nielsen Norman Group）

> Complexity isn't a design failure—complication is.

- 媒体・日付: NN/g 動画「Complex vs. Complicated」, 2026-11-02（ページ表示）
- URL: https://www.nngroup.com/videos/complex-vs-complicated/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 業務の複雑さと画面の複雑化を分ける。「企業向けは複雑でよい」の反論にも、「単純に見せるために機能を削る」の反論にもなる。
