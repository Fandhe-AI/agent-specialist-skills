# designer-industrial 出典台帳: 量産の指針と法令

`../sources.md` から分けたファイル。S38〜S49の項目を収める。凡例（検証区分の意味）は [legend.md](legend.md)、番号とファイルの対応は [sources.md](../sources.md) の表にある。

### S38 Protolabs（英国）「Design Essentials for Injection Moulding」

> A good rule of thumb is to apply 1 degree of draft per 25mm of cavity depth, but that still may not be sufficient depending on the material selected and the mould's capabilities.

- 媒体・日付: Protolabs（成形・試作の受託企業の設計ガイド。取得日の本文）
- URL: https://www.protolabs.com/en-gb/resources/design-tips/design-essentials-for-injection-moulding/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 受託企業の目安（R）。同社の米国ページは単位が違う（次の S）。材料・金型の能力で変わると同文が断っている。

### S39 Protolabs（米国）「Injection Molding Basics」

> A good rule of thumb is to apply 1 degree of draft per 1 inch of cavity depth, but that still may not be sufficient depending on the material selected and the mold's capabilities.
> Parts that are too thick result in unsightly sink, warp and internal voids (pockets of air).

- 媒体・日付: Protolabs（成形・試作の受託企業の設計ガイド。取得日の本文）
- URL: https://www.protolabs.com/resources/design-tips/injection-molding-basics/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 受託企業の目安（R）。英国ページの「25mm あたり 1 度」と米国ページの「1 インチあたり 1 度」は、換算するとほぼ同じ値（1 インチ = 25.4 mm。深さ 60 mm で 2.40 度と 2.36 度）。

### S40 Xometry「Plastic Ribs for Injection-Molding Design」

> The thickness of a rib must be no more than 60% of the nominal wall thickness of the part.
> Rib height must be limited to 3 times the rib thickness to eliminate potential underfilling.
> The draft angle of a rib should be between 0.5 and 1.5 degrees to allow for easy part ejection.

- 媒体・日付: Xometry（製造マーケットプレース企業の設計ガイド。取得日の本文）
- URL: https://www.xometry.com/resources/injection-molding/plastic-ribs-for-injection-molding-design/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 受託企業の目安（R）。リブの値は他社（Hubs・Fictiv）と少しずつ異なる（次の S 以降）。

### S41 Hubs（Protolabs Network）「Injection molding design guide」

> To make the ejection of the part from the mold easier, a draft angle must be added to all vertical walls.
> A minimum draft angle of 2° is recommended.
> When designing ribs:
> Use a thickness equal to 0.5 × main wall thickness
> Add a draft angle of at least 0.25° - 0.5°

- 媒体・日付: Hubs（製造マーケットプレース企業の設計ガイド。取得日の本文）
- URL: https://www.hubs.com/guides/injection-molding/
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 受託企業の目安（R）。1・2 本目は垂直な壁（原文 all vertical walls。本 skill は「外壁」と呼ぶ）の抜き勾配の最小値、4・5 本目は 3 本目の見出し行（When designing ribs:）に続くリブの値。外壁 2°・リブ 0.25〜0.5° など、同じ「抜き勾配」でも部位で値が違い、他社とも一致しない。同ページには、25 mm ごとに 1 度を足す経験則の記述も別にある（本台帳は引用していない）。

### S42 Fictiv「Wall Thickness Recommendations for Injection Molding」

> Fictiv recommends ribs no more than 50% to 60% of the wall thickness that they intersect, and rib height must be kept to a minimum.
> Typically, walls and ribs must have draft angles of between 0.5% and 1% per side

- 媒体・日付: Fictiv（製造マーケットプレース企業の設計ガイドの保存コピー、Wayback Machine, 2026-07-20）
- URL: https://www.fictiv.com/articles/wall-thickness-recommendations-for-injection-molding
- 照合に使った取得先: https://web.archive.org/web/20260720012953/https://www.fictiv.com/articles/wall-thickness-recommendations-for-injection-molding
- 取得日: 2026-11-15
- 検証区分: R
- 備考: 受託企業の目安（R）。引用 2 本目の walls and ribs は、壁とリブの両方に掛かる。抜き勾配の単位が『%』になっている（原文のまま。度との換算は本台帳では行わない）。直接の fictiv.com は取得環境で拒否され、保存コピーで照合した。

### S43 Whipsaw「The Strategy of Color, Material, & Finish」（Chloe Georgiades, 2025-04-04）

> Material refers to the substance used to form a product, and Finish describes the surface treatment or texture applied to that material.
> light-colored plastics tend to be less expensive to colorize, reflect light, and perform better under high-heat manufacturing conditions.
> darker materials tend to hide dirt and imperfections more effectively, making them practical for long-term durability.

- 媒体・日付: Whipsaw（デザイン会社の自社ブログ。実務者の見解）
- URL: https://www.whipsaw.com/latest/the-strategy-of-color-material-finish
- 取得日: 2026-11-15
- 検証区分: B
- 備考: デザイン会社の自社ブログ（実務者の見解で、規格・研究ではない）。CMF の語の定義と、色が製造・汚れの見え方に影響するという実務の目安。A/B テストで色を決めることへの注意も書く。

### S44 Regulation (EU) 2024/1781（Ecodesign for Sustainable Products Regulation）第 5 条・第 2 条

> Ecodesign requirements shall, where relevant, ensure based on the product parameters referred to in Annex I that products do not become prematurely obsolete, for reasons that include design choices by manufacturers, the use of components which are significantly less robust than other components, the impeded disassembly of key components, unavailable repair information or spare parts, software that no longer works once an operating system is updated or software updates that are not provided.
> ‘premature obsolescence’ means a product design feature or subsequent action or omission resulting in the product becoming non-functional or performing less well without such changes of functionality or performance being the result of normal wear and tear;
> ‘durability’ means the ability of a product to maintain over time its function and performance under specified conditions of use, maintenance and repair;

- 媒体・日付: EU 官報（EUR-Lex。保存コピー、Wayback Machine, 2026-11-10）。EUR-Lex 直接は取得環境で認証チャレンジが返るため、保存コピーで照合した
- URL: https://eur-lex.europa.eu/eli/reg/2024/1781/oj/eng
- 照合に使った取得先: https://web.archive.org/web/20261110010848/https://eur-lex.europa.eu/eli/reg/2024/1781/oj/eng
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 法令の本文（2024 年に成立）。ESPR は枠組みで、個々の製品群の要件は委任法令（delegated acts）で定める。製品群ごとの要件が確定したかは本台帳では確認していない（2026-11-15 時点）。

### S45 Regulation (EU) 2024/1781 附属書 I（製品パラメータ）と前文

> ease of repair and maintenance, as expressed through characteristics, availability, delivery time and affordability of spare parts, modularity, compatibility with commonly available tools and spare parts, availability of repair and maintenance instructions, number of materials and components used, use of standard components
> the repairability score be based on a harmonised methodology specified for the product or product group and which aggregates parameters, such as the availability and price of spare parts, the ease of disassembly and the availability of tools, into a single score.

- 媒体・日付: EU 官報（EUR-Lex。保存コピー、Wayback Machine, 2026-11-10）
- URL: https://eur-lex.europa.eu/eli/reg/2024/1781/oj/eng
- 照合に使った取得先: https://web.archive.org/web/20261110010848/https://eur-lex.europa.eu/eli/reg/2024/1781/oj/eng
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 法令の本文。修理しやすさを構成する設計・情報の要素の一覧（附属書 I）。2 本目は前文（recital）で、拘束力のある条文ではなく解釈の指針。

### S46 Regulation (EU) 2023/1542（Batteries Regulation）第 11 条と適用日

> Any natural or legal person that places on the market products incorporating portable batteries shall ensure that those batteries are readily removable and replaceable by the end-user at any time during the lifetime of the product.
> A portable battery shall be considered readily removable by the end-user where it can be removed from a product with the use of commercially available tools, without requiring the use of specialised tools, unless provided free of charge with the product, proprietary tools, thermal energy, or solvents to disassemble the product.
> appliances specifically designed to operate primarily in an environment that is regularly subject to splashing water, water streams or water immersion, and that are intended to be washable or rinseable;
> The derogation set out in point (a) of this paragraph shall only be applicable where such derogation is required to ensure the safety of the user and the appliance.
> Article 11 shall apply from 18 February 2027

- 媒体・日付: EU 官報（EUR-Lex。保存コピー、Wayback Machine, 2026-11-11）
- URL: https://eur-lex.europa.eu/eli/reg/2023/1542/oj/eng
- 照合に使った取得先: https://web.archive.org/web/20261111205040/https://eur-lex.europa.eu/eli/reg/2023/1542/oj/eng
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 法令の本文。ポータブル電池の取り外し・交換の義務（第 11 条）は 2027-02-18 から適用（附属の適用規定の逐語）。第 11 条には例外がある（第 2 項: 洗える・水がかかる環境で使う製品は、安全の確保に必要な場合に限り、専門家だけが取り外せる設計にできる。第 3 項: 電源の連続性が安全に必要な場合など）。本台帳に引用したのは第 1 項の本文と第 2 項(a)の一部で、第 2 項(b)・第 3 項・第 4 項の全文は引用していない。設計に使う前に条文の全体を読む。

### S47 Directive (EU) 2024/1799（Right to repair）第 5 条

> Member States shall ensure that upon the consumer’s request, the manufacturer shall repair goods for which, and to the extent that, repairability requirements are provided for by Union legal acts listed in Annex II.

- 媒体・日付: EU 官報（EUR-Lex。保存コピー、Wayback Machine, 2026-11-11）
- URL: https://eur-lex.europa.eu/eli/dir/2024/1799/oj/eng
- 照合に使った取得先: https://web.archive.org/web/20261111051151/https://eur-lex.europa.eu/eli/dir/2024/1799/oj/eng
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 法令（指令）の本文。製造者の修理義務は、修理しやすさの要件が別の EU 法で定められた製品に限る（附属書 II）。指令は加盟国の国内法化を要する。

### S48 Commission Regulation (EU) 2023/1670（スマートフォン等のエコデザイン要件）

> manufacturers, importers or authorised representatives shall make available to professional repairers at least the following spare parts, including required fasteners, if not reusable, until at least 7 years after the date of end of placement on the market, when present:

- 媒体・日付: EU 官報（EUR-Lex。保存コピー、Wayback Machine, 2026-11-08）
- URL: https://eur-lex.europa.eu/eli/reg/2023/1670/oj/eng
- 照合に使った取得先: https://web.archive.org/web/20261108174406/https://eur-lex.europa.eu/eli/reg/2023/1670/oj/eng
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 法令の本文。スマートフォンの例として、電池・カメラ・外部端子・ボタン等の部品を販売終了後 7 年以上供給する義務（同文に続く列挙）。ここで示す 7 年は、この製品群の値であり、他の製品の目安ではない。

### S49 Commission Regulation (EU) No 666/2013（掃除機のエコデザイン要件）

> Article 1 Subject matter and scope
> This Regulation establishes eco-design requirements for the placing on the market of electric mains-operated vacuum cleaners, including hybrid vacuum cleaners.
> This Regulation shall not apply to: (a) wet, wet and dry, battery operated, robot, industrial, or central vacuum cleaners;
> ‘hybrid vacuum cleaner’ means a vacuum cleaner that can be powered by both electric mains and batteries;
> the hose, if any, shall be durable so that it is still useable after 40 000 oscillations under strain,
> operational motor lifetime shall be greater than or equal to 500 hours.
> information relevant for non-destructive disassembly for maintenance purposes, in particular in relation to the hose, suction inlet, motor, casing and cable

- 媒体・日付: EU 官報（EUR-Lex。保存コピー、Wayback Machine, 2026-02-22。2013 年の官報版）
- URL: https://eur-lex.europa.eu/eli/reg/2013/666/oj/eng
- 照合に使った取得先: https://web.archive.org/web/20260222122346/https://eur-lex.europa.eu/eli/reg/2013/666/oj/eng
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 法令の本文（2013 年の官報版の保存コピー）。第 1 条は、対象を有線（electric mains-operated）の掃除機とし hybrid を含め、battery operated の掃除機を適用外とする（引用 2・3 本目。4 本目は hybrid の定義）。したがって、ホースの 4 万回の揺動・モーター寿命 500 時間・非破壊の分解の情報（5 本目以降）は、有線と hybrid の掃除機の値で、電池式（コードレス）の掃除機には適用されない。後の改正・廃止・置換の有無は本台帳では確認していない。現行の要件か確かめてから使う。
