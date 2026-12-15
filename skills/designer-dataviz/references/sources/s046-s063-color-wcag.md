# designer-dataviz 出典台帳: 色と WCAG（S46〜S63）

[sources.md](../sources.md) から分けた台帳の一部。S46〜S63 の項目を置く。凡例（検証区分 A・B・C・R・U の意味と照合の方法）は [legend.md](legend.md)。

### S46 Fabio Crameri, Grace E. Shephard, Philip J. Heron

> However, colour maps that visually distort data through uneven colour gradients or are unreadable to those with colour-vision deficiency remain prevalent in science.

- 媒体・日付: Crameri, Shephard & Heron、Nature Communications 11, 5444（2020-10-28）の要旨
- URL: https://www.nature.com/articles/s41467-020-19160-7
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 虹色（rainbow-like）と赤緑のカラーマップへの批判の要点

### S47 Fabio Crameri, Grace E. Shephard, Philip J. Heron

> Rainbow, the most-widely used colour map, fails to reproduce a meaningful smooth gradient, yet the other colour maps (see Box 2) are all universally readable.

- 媒体・日付: Crameri, Shephard & Heron、Nature Communications 11, 5444（2020-10-28）の本文（図 2 の説明）
- URL: https://www.nature.com/articles/s41467-020-19160-7
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 虹色は滑らかな勾配を再現しない

### S48 Fabio Crameri, Grace E. Shephard, Philip J. Heron

> Colour maps that include both red and green colours with similar lightness cannot be read by a large fraction of the readership

- 媒体・日付: Crameri, Shephard & Heron、Nature Communications 11, 5444（2020-10-28）の本文
- URL: https://www.nature.com/articles/s41467-020-19160-7
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 明度が近い赤と緑は読者の相当な割合に読めない

### S49 matplotlib 開発チーム

> For many applications, a perceptually uniform colormap is the best choice; i.e. a colormap in which equal steps in data are perceived as equal steps in the color space. Researchers have found that the human brain perceives changes in the lightness parameter as changes in the data much better than, for example, changes in hue.

- 媒体・日付: matplotlib ドキュメント「Choosing Colormaps in Matplotlib」
- URL: https://matplotlib.org/stable/users/explain/colors/colormaps.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 知覚的に均等なカラーマップと、明度の変化がデータの変化として読まれやすいという説明

### S50 Stéfan van der Walt, Nathaniel Smith

> have designed as potential replacements for matplotlib's default, jet

- 媒体・日付: BIDS「A Better Default Colormap for Matplotlib」の解説ページ
- URL: https://bids.github.io/colormap/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: viridis 系が jet の置き換えとして設計されたという経緯

### S51 Anton Mikhailov（Google）

> Because the rate at which the color changes ‘perceptually’ is not constant, Jet is not perceptually uniform

- 媒体・日付: Google Research Blog「Turbo, An Improved Rainbow Colormap for Visualization」2019-08-20
- URL: https://research.google/blog/turbo-an-improved-rainbow-colormap-for-visualization/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: jet が知覚的に均等でない理由の説明

### S52 Anton Mikhailov（Google）

> Today we are happy to introduce Turbo, a new colormap that has the desirable properties of Jet while also addressing some of its shortcomings, such as false detail, banding and color blindness ambiguity.

- 媒体・日付: Google Research Blog「Turbo, An Improved Rainbow Colormap for Visualization」2019-08-20
- URL: https://research.google/blog/turbo-an-improved-rainbow-colormap-for-visualization/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 虹色型でも欠点（偽の細部・縞・色覚の曖昧さ）を直した設計がある、という Google の立場。虹色を一律に禁じる説への反例として使う

### S53 Cynthia Brewer, Mark Harrower（Penn State）

> Number of data classes: 3 4 5 6 7 8 9 10 11 12 Nature of your data: sequential diverging qualitative Pick a color scheme: Only show: colorblind safe print friendly photocopy safe

- 媒体・日付: colorbrewer2.org（ColorBrewer 2.0）の画面の文言
- URL: https://colorbrewer2.org/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 画面の文字列（設定項目）を連結したもの。ColorBrewer が階級数・データの性質（sequential / diverging / qualitative）・色覚への配慮で色を選ぶ道具であること

### S54 axismaps / ColorBrewer

> Readme Apache-2.0 license

- 媒体・日付: GitHub axismaps/colorbrewer
- URL: https://github.com/axismaps/colorbrewer
- 取得日: 2026-11-15
- 検証区分: A
- 備考: GitHub のページの文字列を連結したもの。ColorBrewer のコードのライセンス表示。色の配色定義の利用条件は別途確認が必要

### S55 Masataka Okabe, Kei Ito

> One in twelve Caucasian (8%), one in 20 Asian (5%), and one in 25 African (4%) males are so-called "red-green" colorblind.

- 媒体・日付: Color Universal Design (CUD) 解説ページ、2002-11-20（2008 改訂）
- URL: https://jfly.uni-koeln.de/color/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 赤緑色覚の頻度（男性）。人種別の数値を含むため、使うときは「男性の約 1/12（コーカサス系）」のように範囲を限る

### S56 Masataka Okabe, Kei Ito

> Labels are shown directly within the drawings, connected with thin lines. This way there is no need to compare the colors of two distant objects (lines and their keys). This is often difficult for colorblinds even when the objects are only a few centimeters apart. Thus, the improved drawing can convey enough information even without color.
>
> Do not convey information in color only. Show difference BOTH in color and shape (solid and dotted lines, different symbols, various hatching, etc.).

- 媒体・日付: Okabe & Ito「Color Universal Design (CUD)」解説ページ、2002-11-20（2008 改訂）
- URL: https://jfly.uni-koeln.de/color/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 凡例を使わず直接ラベルを置き、線種・記号を併用する冗長なコーディング。追記行: 色だけで情報を伝えず、色と形の両方で差を示すという同ページの記述（線種・記号の併用）

### S57 Masataka Okabe, Kei Ito

> Colors between yellow and green are all avoided, since they are indistinguishable with yellow and orange.

- 媒体・日付: Okabe & Ito「Color Universal Design (CUD)」解説ページ、2002-11-20（2008 改訂）の Fig. 16 の説明
- URL: https://jfly.uni-koeln.de/color/
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 色覚多様性に配慮したパレットの設計理由（具体の色値は図で、本文からは取れない）

### S58 Bang Wong

> In individuals of Northern European ancestry, as many as 8 percent of men and 0.5 percent of women experience the common form of red-green color blindness

- 媒体・日付: Nature Methods 8, 441「Points of view: Color blindness」2011-05-27（冒頭部のみ公開）
- URL: https://www.nature.com/articles/nmeth.1618
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 北欧系の男性で最大 8 % が赤緑色覚異常

### S59 米国 National Eye Institute

> About 1 in 12 men have color vision deficiency

- 媒体・日付: NEI「Color Blindness」ページ
- URL: https://www.nei.nih.gov/eye-health-information/eye-conditions-and-diseases/color-blindness
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 男性の約 12 人に 1 人が色覚異常（公的機関の説明）

### S60 W3C（WCAG 2.2 Understanding）

> Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.

- 媒体・日付: Understanding SC 1.4.1 Use of Color
- URL: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 色だけで意味を伝えない、という達成基準

### S61 W3C（WCAG 2.2 Understanding）

> The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s)

- 媒体・日付: Understanding SC 1.4.11 Non-text Contrast
- URL: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: UI 部品・必要なグラフィックは隣接色に対して 3:1 以上

### S62 W3C（WCAG 2.2 Understanding）

> Parts of graphics required to understand the content, except when a particular presentation of graphics is essential to the information being conveyed.

- 媒体・日付: W3C WCAG 2.2 Understanding SC 1.4.11 Non-text Contrast
- URL: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 理解に必要なグラフィックの部分が対象（例外あり）

### S63 W3C（WCAG 2.2 Understanding）

> The visual presentation of text and images of text has a contrast ratio of at least 4.5:1
>
> Large-scale text and images of large-scale text have a contrast ratio of at least 3:1

- 媒体・日付: Understanding SC 1.4.3 Contrast (Minimum)
- URL: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- 取得日: 2026-11-15
- 検証区分: A
- 備考: 図中の文字（軸ラベル・注記）の最小コントラスト 4.5:1（大きな文字は 3:1）。追記行: 大きな文字の 3:1
