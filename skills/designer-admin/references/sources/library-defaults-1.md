# designer-admin 出典台帳: OSS・ライブラリの既定値（1）

`sources.md` から主題別に分けた出典台帳の一部（S194〜S221 の 28 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## OSS・ライブラリの既定値

### S194 shadcn/ui 文書: Data Table の整形と既定のページ送り

> Let's format the amount cell to display the dollar amount. We'll also align the cell to the right.
> the table automatically paginates rows into pages of 10
> It doesn't make sense to combine all of these variations into a single component.

- 媒体・日付: shadcn-ui/ui の原稿（コミット日 2026-11-13）
- URL: https://ui.shadcn.com/docs/components/radix/data-table
- URL（原稿）: https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/apps/v4/content/docs/components/radix/data-table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 右揃えは「手順の一つ」として文書に書かれており、既定ではない。既定の 1 ページは 10 行。『全部入りの 1 部品にはしない』という設計思想も同じ文書にある。用途: 既定のままだと数字が左に並ぶ根拠。
- 版: shadcn-ui/ui@e62c943（既定ブランチ先頭）
- ライセンス: MIT

### S195 shadcn/ui ソース: dashboard-01 の KPI カード

> <CardTitle className="text-2xl font-semibold tabular-nums @[250px]/card:text-3xl">

- 媒体・日付: shadcn-ui/ui の原稿（コミット日 2026-11-13）
- URL: https://ui.shadcn.com/blocks
- URL（原稿）: https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/apps/v4/registry/new-york-v4/blocks/dashboard-01/components/section-cards.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: KPI の数字だけ tabular-nums を付け、傾向はアイコン付きバッジ（色だけにしない）。表本体の数字セルには付いていない（S196 で数字セルは右揃えのみ確認）。
- 版: shadcn-ui/ui@e62c943（既定ブランチ先頭）
- ライセンス: MIT

### S196 shadcn/ui ソース: dashboard-01 の表（右揃え・状態バッジ・空・件数）

> header: () => <div className="w-full text-right">Target</div>,
> <Badge variant="outline" className="px-1.5 text-muted-foreground">
> {row.original.status === "Done" ? (
> enableHiding: false,
> className="h-24 text-center" > No results.
> {[10, 20, 30, 40, 50].map((pageSize) => (
> {table.getFilteredRowModel().rows.length} row(s) selected.

- 媒体・日付: shadcn-ui/ui の原稿（コミット日 2026-11-13）
- URL: https://ui.shadcn.com/blocks
- URL（原稿）: https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/apps/v4/registry/new-york-v4/blocks/dashboard-01/components/data-table.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同じブロックの中で、数値の入力欄（Target・Limit）は右揃えにしている一方、状態は色ではなくアイコンと文字のバッジ。0 件は文言のみ（作成導線なし）。ページ内件数の選択肢は 10〜50。選択数の表記あり。
- 版: shadcn-ui/ui@e62c943（既定ブランチ先頭）
- ライセンス: MIT

### S197 shadcn/ui ソース: tasks 例の状態列（アイコンと文字）

> <status.icon className="size-4 text-muted-foreground" />
> <span>{status.label}</span>

- 媒体・日付: shadcn-ui/ui の原稿（コミット日 2026-11-13）
- URL: https://ui.shadcn.com/examples/tasks
- URL（原稿）: https://raw.githubusercontent.com/shadcn-ui/ui/e62c9435fff729a175f38983dee73b2cb4f6a069/apps/v4/app/(app)/examples/tasks/components/columns.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 状態を『アイコン＋文字』で出す例。色に頼らない既定の作りの手本として使える。
- 版: shadcn-ui/ui@e62c943（既定ブランチ先頭）
- ライセンス: MIT

### S198 react-admin ソース: NumberField と Datagrid の既定

> NumberField.textAlign = 'right';
> value.toLocaleString(locales, options)

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/NumberField.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/packages/ra-ui-materialui/src/field/NumberField.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値フィールドは型に textAlign='right' が埋め込まれ、Datagrid が列の揃えに使う（S198 は NumberField 側。DatagridCell が field.type.textAlign を読むことは取得した DatagridCell.tsx の `align={field.props.textAlign || field.type.textAlign}` で確認）。書式は toLocaleString。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S199 react-admin ソース: Datagrid の密度と一括操作の既定

> rowStyle, size = 'small', sx,
> bulkActionButtons = canDelete ? defaultBulkActionButtons : false,

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/Datagrid.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/packages/ra-ui-materialui/src/list/datagrid/Datagrid.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 密度の既定は small（詰め気味）。削除権限があれば一括削除ボタンが既定で付く。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S200 react-admin 文書: Datagrid の見出し固定・空・hover

> `<Datagrid>` has sticky headers, which means that the header row will remain visible even when scrolling down the page.
> the Datagrid will display a message indicating there are no results
> By default, the rows of the datagrid are highlighted when the user hovers over them.
> they can show / hide datagrid columns

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/Datagrid.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/docs/Datagrid.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 見出し固定は既定。行 hover 強調は既定。0 件は文言の既定表示。列の表示切替は構成モード／SelectColumnsButton で提供。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S201 react-admin ソース: SimpleShowLayout の既定（1 列）

> a single-column layout (via Material UI's `<Stack>` component)
> passed to `<Stack>`. Defaults to 1.

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/SimpleShowLayout.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/packages/ra-ui-materialui/src/detail/SimpleShowLayout.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 詳細（Show）の既定は 1 列の積み重ね（label と値）。『見出しに状態や操作を置く』レイアウトは既定では作られない（SimpleShowLayout は項目の Stack のみ）。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S202 react-admin ソース: BooleanField（アイコンと Tooltip）

> <Tooltip title={translate(ariaLabel, { _: ariaLabel })}>
> TrueIcon = DoneIcon,

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/BooleanField.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/packages/ra-ui-materialui/src/field/BooleanField.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 真偽値は Done/Clear のアイコンに Tooltip と aria 用の文言を付ける。色だけにしない既定。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S203 react-admin ソース: Empty（0 件の既定に作成導線）

> <Inbox className={EmptyClasses.icon} />
> const { hasCreate } = useResourceDefinition(props);

- 媒体・日付: marmelab/react-admin の原稿（コミット日 2026-11-13）
- URL: https://marmelab.com/react-admin/List.html
- URL（原稿）: https://raw.githubusercontent.com/marmelab/react-admin/f466cf73330d1458c9e371c5a7bce2659ede5817/packages/ra-ui-materialui/src/list/Empty.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 0 件の既定表示に『作成』導線がある（resource の hasCreate のとき）。多くのライブラリの既定より丁寧。
- 版: marmelab/react-admin@f466cf7（既定ブランチ先頭）
- ライセンス: MIT

### S204 Ant Design 文書: Table の列既定

> | align | The specify which way that column is aligned | `left` \| `right` \| `center` | `left` |
> | size | Size of table | `large` \| `medium` \| `small` | `large` |
> Always visible if not set

- 媒体・日付: ant-design/ant-design の原稿（コミット日 2026-11-16）
- URL: https://ant.design/components/table
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/3b7e2a704d8784a9b3379cd0550fb32d3307504b/components/table/index.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 列の揃えは左が既定、数字を右にするのは利用者の指定。サイズ既定は large（ゆったり）。列の responsive は『既定で全幅に表示』。
- 版: ant-design/ant-design@3b7e2a7（既定ブランチ先頭）
- ライセンス: MIT

### S205 Ant Design 文書: Descriptions の既定（3 列・横並び）

> | layout | Define description layout | `horizontal` \| `vertical` | `horizontal` |
> | column | The number of `DescriptionItems` in a row, could be an object (like `{ xs: 8, sm: 16, md: 24}`) or a number | number \| [Partial<Record<Breakpoint, number>>](https://github.com/ant-design/ant-design/blob/84ca0d23ae52e4f0940f20b0e22eabe743f90dca/components/descriptions/index.tsx#L111C21-L111C56) | 3 |  | × |

- 媒体・日付: ant-design/ant-design の原稿（コミット日 2026-11-16）
- URL: https://ant.design/components/descriptions
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/3b7e2a704d8784a9b3379cd0550fb32d3307504b/components/descriptions/index.en-US.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 詳細的な表示の既定は『横並びのキーと値・3 列』。節見出し・状態・操作は部品の外で作る。
- 版: ant-design/ant-design@3b7e2a7（既定ブランチ先頭）
- ライセンス: MIT

### S206 Ant Design ソース: 並べ替え列の aria-sort

> cell['aria-sort'] = sortOrder === 'ascend' ? 'ascending' : 'descending';

- 媒体・日付: ant-design/ant-design の原稿（コミット日 2026-11-16）
- URL: https://ant.design/components/table
- URL（原稿）: https://raw.githubusercontent.com/ant-design/ant-design/3b7e2a704d8784a9b3379cd0550fb32d3307504b/components/table/hooks/useSorter.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 並べ替え中の列に aria-sort を付ける（状態別に ascending/descending）。他の表部品より a11y の既定が厚い例。
- 版: ant-design/ant-design@3b7e2a7（既定ブランチ先頭）
- ライセンス: MIT

### S207 ProComponents ソース: 状態の Badge（色と文字）

> Success: ({ children }) => <Badge status="success" text={children} />,

- 媒体・日付: ant-design/pro-components の原稿（コミット日 2026-11-15）
- URL: https://pro-components.antdigital.dev/components/table
- URL（原稿）: https://raw.githubusercontent.com/ant-design/pro-components/f96282d68cc1ffe6073e7be774e85d10e3c764ca/src/field/components/Status/index.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 状態は Badge の dot + 文字（色と文字の併記）。ただし定義は Success/Error/Default/Processing/Warning の 5 色相当で、意味は利用者側が割り当てる。
- 版: ant-design/pro-components@f96282d（既定ブランチ先頭）
- ライセンス: MIT

### S208 ProComponents ソース: 密度の選択肢

> export type DensitySize = 'middle' | 'small' | 'large' | undefined;

- 媒体・日付: ant-design/pro-components の原稿（コミット日 2026-11-15）
- URL: https://pro-components.antdigital.dev/components/table
- URL（原稿）: https://raw.githubusercontent.com/ant-design/pro-components/f96282d68cc1ffe6073e7be774e85d10e3c764ca/src/table/components/ToolBar/DensityIcon.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 密度の選択肢は large/middle/small の 3 段階をツールバーから切り替える。
- 版: ant-design/pro-components@f96282d（既定ブランチ先頭）
- ライセンス: MIT

### S209 ProComponents ソース: ProTable の空欄の既定

> columnEmptyText = '-',

- 媒体・日付: ant-design/pro-components の原稿（コミット日 2026-11-15）
- URL: https://pro-components.antdigital.dev/components/table
- URL（原稿）: https://raw.githubusercontent.com/ant-design/pro-components/f96282d68cc1ffe6073e7be774e85d10e3c764ca/src/table/Table.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 空欄は '-'（既定）。『0』や『未設定』との区別は利用者が決める。
- 版: ant-design/pro-components@f96282d（既定ブランチ先頭）
- ライセンス: MIT

### S210 MUI X ソース: 数値列の既定（右揃え・桁区切り）

> type: 'number', align: 'right', headerAlign: 'right',
> valueFormatter: (value?: number) => (isNumber(value) ? value.toLocaleString() : value || ''),

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/column-definition/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/packages/x-data-grid/src/colDef/gridNumericColDef.ts
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数値型の列は右揃え（本文・見出しとも）で、書式は toLocaleString（桁区切り・小数は環境依存）。MUI X は『数字は右』を既定にしているため、列の type を正しく付ければ足りる。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT（packages/x-data-grid/LICENSE。Pro・Premium は商用）

### S211 MUI X ソース: 文字列列と真偽列の揃え

> align: 'center', headerAlign: 'center',

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/column-definition/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/packages/x-data-grid/src/colDef/gridBooleanColDef.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 真偽は中央揃え。文字列は左（gridStringColDef は取得済み。align: 'left' を確認）。日付型に align 指定はなく文字列の既定（左）を継ぐ。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT

### S212 MUI X 文書: ページ送りの既定と上限

> The Data Grid (MIT license) is limited to pages of up to 100 rows.
> By default, each page contains 100 rows.

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/pagination/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/docs/data/data-grid/pagination/pagination.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 1 ページ既定 100 行。フッターに『Rows per page』の選択がある。管理画面で 100 行は一覧性が高い反面、読み取り負荷が高い。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT

### S213 MUI X 文書: 読み込み表示の既定

> `noRowsVariant` (default: `skeleton`)

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/overlays/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/docs/data/data-grid/overlays/overlays.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 読み込みは行が無いときスケルトン、行があるときは linear-progress が既定。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT

### S214 MUI X 文書: アクセシビリティ（行見出し）

> Set `rowHeader: true` on a column that contains a meaningful label for each row

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/accessibility/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/docs/data/data-grid/accessibility/accessibility.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 表の『行の名前になる列』に rowHeader を付けると rowheader 役割になる。既定では付かない（オプトイン）。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT

### S215 MUI X 文書: 列の固定は有料版

> The Data Grid Pro provides column pinning to end users by default

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/column-pinning/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/docs/data/data-grid/column-pinning/column-pinning.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 列の固定は Pro（有料）。MIT 版では使えない。固定列を前提にした設計は、道具の制約を確認する。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT（文書。機能は Pro の商用ライセンス）

### S216 MUI X ソース: 0 件の既定文言

> noRowsLabel: 'No rows',
> noResultsOverlayLabel: 'No results found.',

- 媒体・日付: mui/mui-x の原稿（コミット日 2026-11-13）
- URL: https://mui.com/x/react-data-grid/localization/
- URL（原稿）: https://raw.githubusercontent.com/mui/mui-x/cd6db723523392a2041aa14030aeb1e6ec8632bd/packages/x-data-grid/src/constants/localeTextConstants.ts
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 0 件は『No rows』、検索結果が 0 件は『No results found.』。2 つを区別する既定（文言は素っ気ない）。
- 版: mui/mui-x@cd6db72（既定ブランチ先頭）
- ライセンス: MIT

### S217 TanStack Table 文書: ヘッドレスの定義

> do not provide markup, styles, or pre-built implementations

- 媒体・日付: TanStack/table の原稿（コミット日 2026-11-14）
- URL: https://tanstack.com/table/latest/docs/overview
- URL（原稿）: https://raw.githubusercontent.com/TanStack/table/564a459b74834c77631e0d6fdba7661383bbc1b4/docs/overview.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: TanStack Table はマークアップ・スタイルを持たない。見た目の既定は『利用者の実装』であり、shadcn のような上位の部品が既定を決める。
- 版: TanStack/table@564a459（既定ブランチ先頭）
- ライセンス: MIT

### S218 TanStack Table 文書: 既定のページ送り

> pageSize: 10, // default page size

- 媒体・日付: TanStack/table の原稿（コミット日 2026-11-14）
- URL: https://tanstack.com/table/latest/docs/framework/react/guide/pagination
- URL（原稿）: https://raw.githubusercontent.com/TanStack/table/564a459b74834c77631e0d6fdba7661383bbc1b4/docs/framework/react/guide/pagination.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: ページ送りの既定は 10 行。
- 版: TanStack/table@564a459（既定ブランチ先頭）
- ライセンス: MIT

### S219 Mantine ソース: Table の tabularNums は既定 false

> /** If set, `font-variant-numeric: tabular-nums` style is applied @default false */

- 媒体・日付: mantinedev/mantine の原稿（コミット日 2026-11-15）
- URL: https://mantine.dev/core/table/
- URL（原稿）: https://raw.githubusercontent.com/mantinedev/mantine/b786c430ad370e6c9f7bce224008e996b2634bc3/packages/@mantine/core/src/components/Table/Table.tsx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: tabular-nums は Table の tabularNums で選ぶ（既定 false）。数字の桁そろえは自分で有効にする。
- 版: mantinedev/mantine@b786c43（既定ブランチ先頭）
- ライセンス: MIT

### S220 Mantine 文書: Table の固定見出し・スクロール容器

> To prevent viewport overflow, wrap `Table` with `Table.ScrollContainer`.
> Set `stickyHeader` to make the table header sticky.

- 媒体・日付: mantinedev/mantine の原稿（コミット日 2026-11-15）
- URL: https://mantine.dev/core/table/
- URL（原稿）: https://raw.githubusercontent.com/mantinedev/mantine/b786c430ad370e6c9f7bce224008e996b2634bc3/apps/mantine.dev/src/pages/core/table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 固定見出し・横スクロール容器は部品はあるが利用者が付ける。
- 版: mantinedev/mantine@b786c43（既定ブランチ先頭）
- ライセンス: MIT

### S221 Tabler 文書: 並べ替えは自分で実装し aria-sort も自分で付ける

> Sorting itself is up to you - the classes only style the header.
> Once you wire up sorting, also set `aria-sort` on the `th` to `ascending`, `descending` or `none`.

- 媒体・日付: tabler/tabler の原稿（コミット日 2026-11-14）
- URL: https://docs.tabler.io/ui/components/table
- URL（原稿）: https://raw.githubusercontent.com/tabler/tabler/46bd1d781a964202dc9be180da866f1feed3ccf5/docs/content/ui/components/table.mdx
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 並べ替えの見出しは見た目のクラスだけで、並べ替え自体と a11y は利用者の実装（同ファイル群で aria-sort は 0 件）。
- 版: tabler/tabler@46bd1d7（既定ブランチ先頭）
- ライセンス: MIT
