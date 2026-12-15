# designer-material 出典台帳: トークンと他の公開デザインシステム・基準（S65〜S85）

[sources.md](../sources.md) から分けた台帳の一部。S65〜S85 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S65 Jina Anne（Smashing Podcast #3、書き起こし）

> But it is that much broader application of it with a whole process around it. It even gets into like how you distribute those variables across components, like on a global level or on an individual component level.

> I showed that to the team at Salesforce and then that kind of is where the concept of design tokens spawned off of.

> So, this was a way to store our visual information as data and then, in an automated way, generate the variables or the XML data you needed or the JSON data, whatever format that particular platform looked for.

> let’s say a color doesn’t pass contrast ratios. I didn’t have to then notify the Android team and the iOS team and the web team.

- 媒体・日付: 2019-11-19
- URL: https://www.smashingmagazine.com/2019/11/smashing-podcast-episode-3/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: デザイントークンの発想の当事者の説明（Sass サイトの YAML データから Salesforce の Theo へ）。プラットフォームをまたぐ配信と、1 か所の変更が全体に届く利点。年は述べていない。当事者の回想で、起源の年の確定には使わない。

### S66 Salesforce Lightning Design System（Design Tokens、SLDS 1 の旧サイト）

> Design tokens are the visual design atoms of the design system — specifically, they are named entities that store visual design attributes.

> We use them in place of hard-coded values (such as hex values for color or pixel values for spacing)

- 媒体・日付: 取得時点のページ（日付表示なし）。v1 のサイトへリダイレクトされた
- URL: https://v1.lightningdesignsystem.com/design-tokens/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: トークンは「値の代わりに使う名前付きの実体」という定義。SLDS 1 の旧サイト（最終 URL は v1.lightningdesignsystem.com）で、現行の SLDS 2 の文面とは異なりうる。

### S67 Atlassian Design System（Design tokens）

> Design tokens are name and value pairings that represent small, repeatable design decisions.

- 媒体・日付: 2026-11-15 取得時点の本文
- URL: https://atlassian.design/foundations/tokens/design-tokens
- 取得日: 2026-11-15
- 検証区分: A
- 備考: トークンを「名前と値の組で、小さく繰り返される設計判断を表すもの」と定義する。

### S68 Design Tokens Community Group（安定版 2025.10 の発表）

> The Design Tokens Community Group today announced the first stable version of the Design Tokens Specification (2025.10)

> The specification was developed by more than 20 editors and authors

- 媒体・日付: 2025-10-28
- URL: https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: DTCG が第 1 の安定版（2025.10）を発表。W3C Community Group の発表で、W3C 標準ではない（次項）。

### S69 Design Tokens Technical Reports 2025.10（ステータス）

> Final Community Group Report 28 October 2025

> It is not a W3C Standard nor is it on the W3C Standards Track.

> This specification is considered stable

> This document was published by the DTCG as a Candidate Recommendation following the definitions provided by the W3C process.

> While not a W3C recommendation, this classification is intended to clarify that, after extensive consensus-building, this specification is intended for implementation.

> Design tokens were created by the Salesforce design system team, and the name comes from them

- 媒体・日付: 2025-10-28
- URL: https://www.designtokens.org/tr/2025.10/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 区分は「Final Community Group Report」。W3C Standards Track ではない。同ページには「Candidate Recommendation として公開」という一文もある（W3C の手続きの用語を借りた分類で、勧告ではないと同ページが明記）。トークンの考案は Salesforce の設計システムチーム（Jon と Jina）に帰属すると仕様自身が書くが、年は書いていない。

### S70 Design Tokens Community Group（FAQ）

> Start using the specification for production today, especially for new projects.

> It defines the format for token exchange while leaving organizational strategy to design system teams.

- 媒体・日付: 2026-11-15 取得時点（日付表示なし）
- URL: https://www.designtokens.org/faq/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 本番での利用を勧める記述。同ページは「仕様は活発に改訂中（Still evolving）」「W3C Standards Track ではない」とも書く（絵文字付きの行のため引用には含めず、ここに記す）。仕様は交換の形式を定め、組織の運用は定めない。

### S71 Design Tokens Format Module 2025.10

> A design token's value can be a reference to another token. The same value can have multiple names or aliases.

> An object with a $value property is a token.

> The parent object's key is the token name.

> the following MIME type SHOULD be used for design token files: application/design-tokens+json

> The following file extensions are recommended by this spec: .tokens .tokens.json

> The curly brace syntax is specifically designed for referencing complete token values and always resolves to the $value property of the target token.

> The value MUST be an object containing a numeric value (integer or floating-point) and unit of measurement ("px" or "rem").

> Name: "token name" Type: "color" Value: Color Space: "srgb" Components: [1, 0, 0]

> Otherwise, if any of the token's parent groups have a $type property, then the token's type is inherited from the closest parent group with a $type property.

> $description No A plain JSON string describing the group's purpose

- 媒体・日付: 2025-10-28
- URL: https://www.designtokens.org/tr/2025.10/format/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: エイリアス（他トークンへの参照）、メディアタイプ application/design-tokens+json、拡張子 .tokens / .tokens.json。2・3 番目の引用は、$value を持つオブジェクトがトークンで、親の key がトークン名になるという規則（仕様本文の例では "$type" と "$value" を持つ JSON として書かれる）。6 番目の引用は、波括弧の参照（`{group.token}` の形）が参照先の `$value` に解決されること。7 番目の引用は dimension の値が数値と単位（"px" か "rem"）を持つオブジェクトであること（原文は "px" と "rem" をコード書式で囲む。引用はその書式を外して空白を詰めた）。8 番目の引用は、色の最小例を仕様自身が文章にしたもので、色の値が色空間と成分の配列を持つこと。成分の範囲や hex の扱いは Color module の文面で、S71 では未転記（S95 で転記した。仕様の例には hex を併記したものがある）。9 番目の引用は、グループに置いた $type が、その下のトークンの型として継承されること。10 番目の引用は、グループの $description が任意の文字列であること（仕様のグループの項目表の 1 行）。

### S72 GOV.UK「Government Design Principles」9. Be consistent, not uniform

> Contents 1. Start with user needs 2. Do less 3. Design with data 4. Do the hard work to make it simple 5. Iterate. Then iterate again 6. This is for everyone 7. Understand context 8. Build digital services, not websites 9. Be consistent, not uniform 10. Make things open: it makes things better 11. Minimise environmental impact

> Be consistent, not uniform We should use the same language and the same design patterns wherever possible. This helps people get familiar with our services, but when this isn’t possible we should make sure our approach is consistent. This isn’t a straitjacket or a rule book.

- 媒体・日付: 原則は 2012-04-03 公開、2025-04-02 更新（現在の 11 原則の版。9 番目の文言が 2012 年のものとは言えない）
- URL: https://www.gov.uk/guidance/government-design-principles
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 「一貫していて、画一ではない」。同じ言葉・パターンを使うが、拘束衣でも規則集でもない。Open Government Licence v3.0 のもとで公開。画一化批判に対する公共分野のシステムの明示的な答え。

### S73 GOV.UK「Government Design Principles」2. Do less

> If we’ve found a way of doing something that works, we should make it reusable and shareable instead of reinventing the wheel every time.

- 媒体・日付: 同上（2025-04-02 更新の版）
- URL: https://www.gov.uk/guidance/government-design-principles
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 機能が動いているなら再利用・共有可能にする、という原則。デザインシステムの存在理由に直結。

### S74 GOV.UK Design System「Contribution criteria」

> Useful There is evidence that this component or pattern would be useful for many teams or services.

> Unique It does not replicate something already in the Design System.

> Usable It has been tested in user research and shown to work with a representative sample of users, including those with disabilities.

> Consistent It reuses existing styles and components in the Design System where relevant.

> Versatile The implementation is versatile enough that the component or pattern can be used in a range of different services that may need it.

- 媒体・日付: 2026-11-15 取得時点（日付表示なし）
- URL: https://design-system.service.gov.uk/community/contribution-criteria/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 貢献の受け入れ基準（Useful・Unique・Usable・Consistent・Versatile。5 項目すべてを引用に含める）。新規提案は「複数チームで有用な証拠」と「既存と重複しないこと」を要する。貢献モデルの具体例。ライセンス: ページのフッターに Open Government Licence v3.0（except where otherwise stated）の表示（2026-11-15 に確認）。

### S75 GOV.UK Design System「Component lifecycle statuses」

> We currently use 2 component statuses on the GOV.UK Design System website: Trial - these components have a trial status tag Stable - these components do not have a tag

> Components that have been in trial status for 6 months will move to stable status if we do not receive any negative feedback.

> deprecates components that do not adapt to evolving user needs, current research and technologies

- 媒体・日付: 2026-11-15 取得時点（日付表示なし）
- URL: https://design-system.service.gov.uk/community/component-lifecycle-statuses/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: コンポーネントの状態は Trial と Stable の 2 つ。Trial は 6 か月で、否定的な反応が無ければ Stable へ。利用者調査で状態の表示は好意的に受け取られた、と同ページが書く。ライセンス: ページのフッターに Open Government Licence v3.0（except where otherwise stated）の表示（2026-11-15 に確認）。

### S76 GOV.UK Design System「Extending and modifying components in production」

> Styles, components and patterns in the GOV.UK Design System use the govuk- prefix.

> This will work in the short term but may break if you install an update relying on the component’s previous behaviour.

> When writing code for your application, use a different prefix, like app-.

> If you make a modification involving CSS you might decide to write a selector that targets a GOV.UK Design System class and change its CSS properties.

- 媒体・日付: 2026-11-15 取得時点（日付表示なし）
- URL: https://design-system.service.gov.uk/get-started/extending-and-modifying-components/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: システムの CSS を直接上書きすると更新で壊れうる（2 番目の引用）。2 番目の引用の「This」が指すのは、4 番目の引用の「GOV.UK Design System のクラスを狙うセレクターを書いて、その CSS のプロパティを変える」やり方（上書き）。拡張の流儀の公式の例。利用側は別の接頭辞（app- など）を使う（3 番目の引用）。ライセンス: ページのフッターに Open Government Licence v3.0（except where otherwise stated）の表示（2026-11-15 に確認）。

### S77 GOV.UK Design System「Community principles」

> Reuse as much as possible and iterate based on user needs.

> Share work in progress as early as possible.

- 媒体・日付: 2026-11-15 取得時点（日付表示なし）
- URL: https://design-system.service.gov.uk/community/community-principles/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: コミュニティの原則（既存から始める・貢献を返す・オープンで正直に）。

### S78 IBM Carbon Design System「Contributing overview」

> New experimental components in the discovery phases of design and development should be created through IBM’s Carbon Labs, a dedicated environment for explorations, separate from the stable design system assets.

> All requirement categories must be completed before a component can be considered done.

- 媒体・日付: ページ表示の最終更新 2026-09-01
- URL: https://www.carbondesignsystem.com/getting-started/contributing/overview
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 実験段階の部品は Carbon Labs（安定アセットと分離）で育て、done の基準を満たしてから本体へ。貢献の経路を段階で分ける例。

### S79 carbon-design-system/carbon（README）

> Carbon is IBM's open-source design system for products and experiences.

- 媒体・日付: 2026-11-15 取得時点（main ブランチ）
- URL: https://raw.githubusercontent.com/carbon-design-system/carbon/main/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Carbon は IBM のオープンソースのデザインシステム。Markdown の生ファイルで、空白の正規化のみ。

### S80 Shopify（Polaris references）

> All app surfaces use Polaris, Shopify's unified UI framework built on web components, to deliver a consistent experience across the platform.

- 媒体・日付: 2026-11-15 取得時点（日付表示なし）
- URL: https://shopify.dev/docs/api/polaris
- 取得日: 2026-11-15
- 検証区分: A
- 備考: Polaris は現在 Web Components ベースの統一 UI フレームワークとして shopify.dev で文書化されている。以前の React ベースの Polaris の扱いは今回確認していない。

### S81 microsoft/fluentui（README）

> Combining Fluent UI React v9 components with Fluent UI React v8 or v0 components is possible and allows gradual migration to Fluent UI v9.

- 媒体・日付: 2026-11-15 取得時点（master ブランチ）
- URL: https://raw.githubusercontent.com/microsoft/fluentui/master/README.md
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 版をまたいで混在させ、段階的に移行する方式（v8 → v9）。移行計画の実例。Fluent 2 の公式サイトは JavaScript 描画で、原則の本文は取得できていない。Markdown の生ファイル。

### S82 Semantic Versioning 2.0.0（semver.org）

> Given a version number MAJOR.MINOR.PATCH, increment the: MAJOR version when you make incompatible API changes MINOR version when you add functionality in a backward compatible manner PATCH version when you make backward compatible bug fixes

- 媒体・日付: 2026-11-15 取得時点（仕様 2.0.0）
- URL: https://semver.org/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: MAJOR は互換性を壊す変更、MINOR は後方互換の機能追加、PATCH は後方互換の修正。デザインシステムのバージョニングに使う際は、「何を互換性とみなすか」（見た目の変更を MAJOR にするか）をチームで決める必要がある（本 skill の注記）。

### S83 W3C WCAG 2.2「Understanding SC 1.4.3 Contrast (Minimum)」

> The visual presentation of text and images of text has a contrast ratio of at least 4.5:1, except for the following:

> Large-scale text and images of large-scale text have a contrast ratio of at least 3:1;

> Text or images of text that are part of an inactive user interface component, that are pure decoration, that are not visible to anyone, or that are part of a picture that contains significant other visual content, have no contrast requirement.

- 媒体・日付: 2026-11-15 取得時点（WCAG 2.2）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: テキストのコントラスト比は 4.5:1 以上、大きい文字は 3:1 以上。3 番目の引用は例外の 1 つ（Incidental）で、無効（inactive）な部品の文字にはコントラストの要件が無いこと。

### S84 W3C WCAG 2.2「Understanding SC 1.4.11 Non-text Contrast」

> The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s):

> User Interface Components Visual information required to identify user interface components and states, except for inactive components

> Graphical Objects Parts of graphics required to understand the content, except when a particular presentation of graphics is essential to the information being conveyed.

> Logos and logotypes: The brand logo of an organization or product is the representation of that organization, and is generally presented in the brand's specific colors; it is therefore exempt.

- 媒体・日付: 2026-11-15 取得時点（WCAG 2.2）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: UI 部品の状態を識別する視覚情報とグラフィックは隣接色に対し 3:1 以上。2 番目の引用は対象の 1 つ目（UI 部品とその状態を識別するのに要る視覚情報）で、無効な部品は除かれる。3 番目の引用は対象の 2 つ目（内容を理解するのに要るグラフィックの部分）で、ある見せ方が伝える情報にとって本質的な場合は除かれる。4 番目の引用は、ブランドのロゴ・ロゴタイプは例外（exempt）という同ページの記述。ロゴに 3:1 を求めるのは、WCAG の要件でなく本 skill の目安。

### S85 W3C WCAG 2.2「Understanding SC 2.5.8 Target Size (Minimum)」

> The size of the target for pointer inputs is at least 24 by 24 CSS pixels

- 媒体・日付: 2026-11-15 取得時点（WCAG 2.2）
- URL: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: ポインタ入力のターゲットは 24×24 CSS px 以上（例外あり）。Android の 48dp の推奨（S31）とは別の基準。
