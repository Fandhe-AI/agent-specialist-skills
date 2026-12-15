# designer-ux-writing 出典台帳: 用語と用語集・翻訳と国際化

`sources.md` から主題別に分けた出典台帳の一部（S087〜S102 の 16 件）。台帳全体の索引と探し方は [sources.md](../sources.md)、検証区分の凡例は [legend-and-attribution.md](legend-and-attribution.md) を見る。

## 用語と用語集

### S087 Apple Human Interface Guidelines（Writing）

> Create a list of common terms, and reference that list to keep your language consistent.

- 媒体・日付: Apple HIG「Writing」（取得時点の JSON）
- URL: https://developer.apple.com/design/human-interface-guidelines/writing
- URL（原稿）: https://developer.apple.com/tutorials/data/design/human-interface-guidelines/writing.json
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 用語リストで一貫させる。Apple 著作物（全権利留保）。designer-apple の先例に倣い、出典を明示した短い引用に限る

### S088 Google developer documentation style guide（Writing for a global audience）

> If you use different names for the same thing, translators might think you're referring to different concepts

- 媒体・日付: Google developer documentation style guide「Write for a global audience」（Last updated 2026-10-02）
- URL: https://developers.google.com/style/translation
- 取得日: 2026-11-16
- 検証区分: A
- 備考: CC BY 4.0（ページ末尾「the content of this page is licensed under the Creative Commons Attribution 4.0 License」）。AI 生成の Page Summary 欄は引用対象から除外

### S089 IBM Carbon Design System（Action labels glossary）

> Use OK only when such a label is not available.

- 媒体・日付: Carbon「Action labels」用語集（src/data/guidelines/glossary.js、commit 5e9cd1d）
- URL: https://www.carbondesignsystem.com/building-blocks/foundations/content
- URL（原稿）: https://raw.githubusercontent.com/carbon-design-system/carbon-website/5e9cd1da43c32d3d3b991dc947b427f674da61a8/src/data/guidelines/glossary.js
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 同じ用語集で Delete（破棄）と Remove（文脈から外すだけ）を区別する。旧 Action labels 頁の URL は Content の総合頁へ転送され、個別頁は確認できなかった。Apache-2.0（carbon-website リポジトリ）。リポジトリは archived（Web サイトは PayloadCMS へ移行）なので時点情報として扱う。文書 URL は旧 URL（carbondesignsystem.com/components/... など）の転送先として 2026-11-16 に確認した新 URL。新サイトの本文が同文かは未照合

### S090 文化審議会「公用文作成の考え方」（建議）

> その際、次に示す外来語への対応に関する四つの考え方（「そのまま使う」「言い換える」「説明を付けて使う」「使い方を工夫する」）が参考となる。

- 媒体・日付: 文化審議会 建議「公用文作成の考え方」本文・解説（PDF）、令和4年1月7日（2022-01-07）
- URL: https://www.bunka.go.jp/seisaku/bunkashingikai/kokugo/hokoku/pdf/93651301_01.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 外来語の扱いを「定着度と読み手」で 4 通りに分ける。例は「ストレス」（そのまま）、「アジェンダ→議題」（言い換え）。カタカナ語の禁止ではなく判断の枠組み。直前に「書き手が判断するものである」とある。文書とライセンスは S103 の備考を参照

### S091 国立国語研究所「外来語」言い換え提案の報告書（田中牧郎「本報告書の目的」）

> 国立国語研究所は，平成14年8月，有識者からなる「外来語」委員会を設置し，公共性の高い媒体で使われている，国民にとって分かりにくい外来語を，分かりやすくするための言葉遣いの工夫の検討に着手した。

- 媒体・日付: 国立国語研究所 報告書 126（「外来語」言い換え提案を支えた調査研究）の「本報告書の目的」（PDF。刊行年は本文で未確認）
- URL: https://www2.ninjal.ac.jp/gairaigo/Report126/houkoku_mokuteki.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 背景に「第 22 期国語審議会の答申（平成 12 年 12 月）」の基本方針（分かりにくい外来語は言い換えるか説明を付ける）があると書く。言い換え提案の本体（4 回分の語の一覧）は取得していない。ライセンス未確認のため短い引用にとどめる

### S092 文化庁「令和6年度 国語に関する世論調査」結果の概要

> 「カタカナ語は分かりにくいから」を選択した人の割合が最も高く、64.1％となっている。

- 媒体・日付: 文化庁、令和6年度（調査は 2025 年 1 月 14 日〜3 月 4 日、全国 16 歳以上、有効回答 3,498 人（58.3%）、郵送法）
- URL: https://www.bunka.go.jp/koho_hodo_oshirase/hodohappyo/pdf/94274201_02.pdf
- 取得日: 2026-11-16
- 検証区分: A
- 備考: カタカナ語が交じる文について、好ましい 21.8%・好ましくない 28.8%・何も感じない 48.3%。好ましくない人（全体の 28.8%）の理由の最多が「分かりにくい」64.1%。数値: 出典あり。郵送法に変わった令和 2 年度より前の結果とは比較に注意と調査自身が書く。ライセンスは文部科学省ウェブサイト利用規約

## 翻訳と国際化

### S093 Mailchimp Content Style Guide（Writing for Translation）

> Mailchimp’s voice is conversational and informal. However, in some cultures, informal text may be considered offensive.

- 媒体・日付: Mailchimp Content Style Guide「Web elements」／照合に使った commit c369d82（2022-05-04）
- URL: https://styleguide.mailchimp.com/writing-for-translation/
- URL（原稿）: https://raw.githubusercontent.com/mailchimp/content-style-guide/c369d8287c21446e86c35dddac6fbd4fdb97b863/13-writing-for-translation.html.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 自社の声が文化によっては失礼になり得る、という自己限定。多言語の調子設計の論点。CC BY-NC 4.0（00-index.html.md に明記。「credit Mailchimp」を求める）。非営利条件のため、配布 skill 本文への逐語転載は著者判断。要旨での利用を推奨

### S094 GOV.UK publishing guidance（Consider translations）

> Do not add translated text on the same page as the English version, as it creates problems for users with assistive technology like screen readers.

- 媒体・日付: GOV.UK「Writing to GOV.UK standards」Consider translations
- URL: https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/plan-manage-content/consider-translations/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 併記の禁止とその理由（支援技術）。多言語の文言設計の論点。OGL v3.0（gov.uk フッター「All content is available under the Open Government Licence v3.0, except where otherwise stated」）

### S095 Google Technical Writing（Error messages: Set the right tone）

> Different cultures interpret apologies differently.

- 媒体・日付: Google「Error messages: Set the right tone」（Last updated 2025-03-31）
- URL: https://developers.google.com/tech-writing/error-messages/set-tone
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 謝罪表現の文化差。日本語版の文言設計で重要。CC BY 4.0（ページ末尾「the content of this page is licensed under the Creative Commons Attribution 4.0 License」）。AI 生成の Page Summary 欄は引用対象から除外

### S096 Mozilla L10n documentation（Localization best practices for developers）

> Splitting sentences into several keys often inadvertently presumes a grammar, a sentence structure, and such composite strings are unnecessarily difficult to translate.

- 媒体・日付: mozilla-l10n/documentation「dev_best_practices.md」（commit 56a8305、2026-11-04）
- URL: https://mozilla-l10n.github.io/documentation/localization/dev_best_practices.html
- URL（原稿）: https://raw.githubusercontent.com/mozilla-l10n/documentation/56a8305aebd3811db5463328ccf1af87ff5b3dbf/src/localization/dev_best_practices.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 文の分割（連結）禁止。CC BY 4.0（リポジトリ LICENSE）

### S097 Mozilla L10n documentation（Localization best practices for developers）

> If a string contains a variable, always add a placeholder to the string to allow the localizer to change the word order if necessary.

- 媒体・日付: mozilla-l10n/documentation「dev_best_practices.md」（commit 56a8305、2026-11-04）
- URL: https://mozilla-l10n.github.io/documentation/localization/dev_best_practices.html
- URL（原稿）: https://raw.githubusercontent.com/mozilla-l10n/documentation/56a8305aebd3811db5463328ccf1af87ff5b3dbf/src/localization/dev_best_practices.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 語順を訳者が変えられるようにする。CC BY 4.0

### S098 ICU User Guide（Formatting Messages）

> If the user-visible string were concatenated directly from fragments and formatted elements, then translators would not be able to rearrange the pieces

- 媒体・日付: ICU User Guide「Formatting Messages」（unicode-org/icu commit bf835ba、2026-10-10）
- URL: https://unicode-org.github.io/icu/userguide/format_parse/messages/
- URL（原稿）: https://raw.githubusercontent.com/unicode-org/icu/bf835bad36a09828051dd8cc6f58bb62bac93fde/docs/userguide/format_parse/messages/index.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: Unicode License V3（リポジトリ LICENSE）

### S099 Unicode CLDR（Plural Rules）

> also used if the language only has a single form

- 媒体・日付: CLDR「Plural Rules」（unicode-org/cldr docs/site、commit c0b65ae、2026-11-12）
- URL: https://cldr.unicode.org/index/cldr-spec/plural-rules
- URL（原稿）: https://raw.githubusercontent.com/unicode-org/cldr/c0b65ae35609ff36b5fd593fdb0176ba092054f8/docs/site/index/cldr-spec/plural-rules.md
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 複数形カテゴリ other の説明の一部（日本語は other のみ）。リポジトリ LICENSE で LDML 仕様以外は Unicode License V3

### S100 Android Developers（String resources: Quantity strings）

> The selection of which string to use is made solely based on grammatical necessity.

- 媒体・日付: Android Developers「String resources」（Last updated 2026-10-23）
- URL: https://developer.android.com/guide/topics/resources/string-resource
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 数の分岐を「0 件」などの見た目の分岐に流用しない根拠。続けて、英語では数量が 0 でも zero の文字列は使われないと書く。CC BY 2.5（developer.android.com/license）

### S101 W3C Internationalization（Working with Composite Messages）

> Composite messages dynamically compose a single message from more than one text string.

- 媒体・日付: W3C Internationalization 記事「Working with Composite Messages」（Richard Ishida, W3C。初出 2006-03-30、実質更新 2021-08-24）
- URL: https://www.w3.org/International/articles/composite-messages/
- 取得日: 2026-11-16
- 検証区分: A
- 備考: 断片の連結が他言語で一致（性・数）を壊す仕組みを説明。ページ内のライセンスの表示はフッターが JS 生成で取得できていない。逐語は短く、出典を明記して引く。 ライセンス未確認（2026-11-23 に取得した次のページの HTML にライセンスへの直接のリンクが無い: https://www.w3.org/International/articles/composite-messages/）。

### S102 W3C Internationalization（Text size in translation）

> the smaller the source message, the higher the likely translation length

- 媒体・日付: W3C Internationalization 記事「Text size in translation」（Richard Ishida, W3C。初出 2007-07-03）
- URL: https://www.w3.org/International/articles/article-text-size
- 取得日: 2026-11-16
- 検証区分: A
- 備考: IBM の指針から引いた英語→欧州語の平均膨張率の表（10 字以下 200〜300% 等）を載せる。数値は IBM の二次引用で、IBM 原典は未照合。短く引く。 ライセンス未確認（2026-11-23 に取得した次のページの HTML にライセンスへの直接のリンクが無い: https://www.w3.org/International/articles/article-text-size）。
