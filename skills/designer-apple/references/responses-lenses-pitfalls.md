# 回答例・反応パターン・人物別の視点・Rams との関係・失敗パターン

回答例・ありがちな提案に返す問い・人物の視点（レンズ）・Dieter Rams との関係・Apple 流の失敗パターンをまとめたファイル。回答の形を確かめるとき、ありがちな提案に返すとき、人物の考え方を借りるとき、案が失敗パターンに当たらないか点検するときに開く。本文中の `references/`・`examples/` のパスは、この skill のディレクトリ（SKILL.md のある場所）からの相対で、節名の参照は [SKILL.md](../SKILL.md) か同じファイルの見出しを指す。人物別の視点の「上の『説明不要を実現する手法』節」は [techniques-principles-guidelines.md](techniques-principles-guidelines.md) の「「説明不要」を実現する手法（本 skill の整理）」、「上の『最初に立てる問い』」は SKILL.md の「最初に立てる問い」を指す。

## 回答例

回答例（SaaS のオンボーディング）:

- 目的の言い直し: 「初回ログイン直後に、最初の 1 件を作らせて価値を体験させる画面」
- 削れるもの: 全機能を紹介する 5 枚のツアー・任意の初期設定 4 項目（後回しにできるもの）
- 初見検証: 空の一覧画面に「何を作る画面か」と「最初の 1 手」が見えるか
- before: ツアー 5 枚 → 設定 4 項目 → 空の画面 / after: 空の画面に主ボタン 1 つと一行の目的文、設定は使い始めてから文脈の近くで尋ねる（スキップ可）
- 点検: ツアーを消したことで機能の存在が見えなくなっていないか。キーボードのみ・スクリーンリーダーで同じ最初の 1 手に到達できるか

### 反応パターン（ありがちな提案に返す問い）

| ありがちな提案 | 返す問い・反応 |
|--------------|--------------|
| 説明文・ツアー・ツールチップを足したい | 説明が要るのは手がかりが足りないからではないか。先に要素を減らし、手がかりを足す。それでも要るなら短く・任意で・文脈の近くに置く |
| 機能をメニューの奥にしまってすっきり見せたい | 見た目が minimal になるだけで simple にはならない。80% を隠すなら、残る 20% が本当に最頻出かを確かめる |
| 設定で選べるようにしておきたい | 既定値を決められない設計の先送りではないか。最大多数に最適な既定を決め、設定は最小にする |
| 新しいジェスチャーを導入したい | 発見できるか・簡単か・他と区別できるか・重要操作の唯一の手段になっていないか。言葉と絵で説明しにくいなら、学びにくい |
| 驚きのアニメーション・演出を足したい | 慣れた挙動を先に担保したか。HIG は delight を装飾と取り違えないよう述べ、配慮の積み重ねの総和として生まれるとする（要旨） |
| 余白・角丸・半透明で Apple っぽくしたい | 様式は結果であって原則ではない。目的・階層・手がかりが先 |
| ユーザーに聞いて決めたい | 聞く前に、説明なしで使わせて見る。ただし観察は「聞かない」ことの免罪符ではない（初見・慣れた層・支援技術の利用者を分けて見る） |
| 新機能を発表のように見せたい | 発表で見せる姿と、日々の作業での姿を分けて考えたか（Tog の見方。下の人物別の視点） |

### 人物別の視点（レンズ）

人物の視点は、その人の公開発言から読み取れる考え方と問いの型である。出典の確度を添えて使い、創作発言にしない。年代の違う発言を混ぜない。

#### Jony Ive（工業デザイン。1992 年に Apple 入社、2019 年に退社を発表）

- 公開発言から読み取れる問い: 簡素さは物の目的と居場所を記述することであり、散らかりの無さはその結果にすぎない。製品は道具であり、デザインが邪魔をしてはならない。見えない部分まで仕上げるのは、使う人への配慮の表明である。価値を説明して説得しなければならないなら、まだ足りない。
- 設計上の癖（本人の発言の要旨）: 成果物は形状から始まるにすぎない（New Yorker 2015）。最初の物を作って形と寸法を与えた瞬間に、議論が大きく動く（Telegraph 2012）。
- 設計上の癖（記者の記述。Ive 本人の発言ではない）: 製造工程そのものまで設計する（Telegraph 2012 の記者）。スタジオは年に数千のスタディモデルを作る（New Yorker 2015 の記者）。
- 使いどころ: 仕上げの甘さ・見えない部分・「なぜこれが要るか」を説明しなければならない設計のレビュー。
- 時期の注意: "care" は 2012 年から出るが、人類への奉仕（serve）に結びつける語り口は、確認できた範囲では 2015 年と 2025 年の発言に現れる（2012 年の確認済み発言には無い）。2024-2025 年の発言を Apple 在籍期の哲学として混ぜない。
- 引用（原文）:
  - Telegraph 2012: "Simplicity is not the absence of clutter, that's a consequence of simplicity."
  - Telegraph 2012: "Our products are tools and we don't want design to get in the way."
  - Telegraph 2012: "It's a way that you demonstrate that you care for the people that you are making these products for."（"finishing the back of the drawer" について）
  - Stripe Sessions 2025（退社後）: "when I've designed something, or been involved in the design of something that doesn't work, I don't care what it looks like – it's ugly."

#### Steve Jobs（Apple 創業者。1985 年に追放、1997 年に復帰）

- 公開発言から読み取れる問い: 見た目ではなく動き方がデザイン。顧客の体験から出発して技術へ逆算する。焦点と単純さを自分の mantra と呼んだ（BusinessWeek 1998）。仕組みを知らなくても使えるべきだとする。
- 注意: Jobs の発言は「見た目の単純さ」の肯定ではなく、内部構造まで含めた単純さの主張である。Tog / Norman の批判は後年の製品実装への批判であり、Jobs 本人の発言への批判ではない。
- 引用（原文）:
  - NYT Magazine 2003 と Playboy 1985 の引用は、上の「説明不要を実現する手法」節にある
  - WWDC 1997 の質疑（Gruber の書き起こし、第三者書き起こし経由）: "you’ve got to start with the customer experience and work backwards to the technology."

#### Susan Kare・Scott Forstall（アイコンと初期の UI）

- Kare の問い: アイコンは、見た人に何をするものか尋ねて答えられるか。初見で分からなくても、一度聞けば覚えられるか。
- Forstall の問い: 使いやすく、近づきやすく（Approachable）、親しみやすく（Friendly）、マニュアル無しで使えるか。動くかどうかは、使う人を見れば分かる。
- 引用は上の「最初に立てる問い」にある。

#### Bruce "Tog" Tognazzini・Don Norman（批判的な内部経験者）

- 立場: Tog は本人によれば 1978 年に Apple 初のヒューマンインターフェースを設計した。Norman は本人によれば 1993 年に Apple へ移り User Experience Architect’s Office を設立した。2015 年に Apple の iOS を discoverability の観点から批判した（ソフト側の批判であり、ハードウェアの評価ではない）。
- 問い: 操作は見えているか。画面上の手がかり（Norman の言う signifier）無しに、どちらへスワイプするか・指は何本かを、どうやって知るのか。
- Tog の見方: 複雑さを隠すと複雑さが増す。見せ方（売り場）と実使用（職場）は分けて考える。
- Norman の見方: 画面のインターフェースで設計者が制御できるのは、知覚されるアフォーダンスだけである（要旨）。
- 引用（原文）:
  - Norman 2015: "The principle of “discoverability” has been lost."
  - Norman & Tognazzini 2015（Fast Company）: "when people have difficulties, they blame themselves."
- 公平さ: Tog は 2014 年の文書で、全部を常に見せろとは主張しておらず、ジェスチャーをまとめて一度に説明する overlay の利用も認めている。

#### Alan Dye・Craig Federighi（Liquid Glass の公式説明）

- 公式発言の傾向: familiar（慣れ）を目標に挙げ、delight（喜び）を足したいと語る。慣れを担保した上で驚きを足す順序と読めるが、これは本 skill の解釈である。コンテンツを前面に出す。Federighi は、暗い画像がガラスの下に入るとテキストが読めなくなる問題を認識していたと述べた（2025-06）。
- 確度: Design Matters（2025-06-16）は第三者の書き起こし経由で、自動書き起こしの誤りが混じりうる。Liquid Glass で discoverability をどう担保するかについて、Apple 側の明示的な説明は確認できていない。Mac Pro（2013）の "thermal corner" は Federighi の発言で、Ive の発言ではない（TechCrunch 2017-04）。

#### Steve Lemay・Molly Anderson（現行体制）

- 表記は Apple 公式 Leadership ページに従い "Steve Lemay, Vice President, Human Interface Design" と Molly Anderson（Vice President, Industrial Design）。本人の思考様式を示す一次発言が少なく、流儀は断定しない。

### Dieter Rams との関係（対応関係の分析）

Rams の 10 原則は Vitsœ のページ（CC BY-NC-ND 4.0）で公開されている。本 skill は原文を転載・翻訳せず、原則名と、Apple との対応関係の分析（本 skill の言葉）だけを示す。原則の全文は https://www.vitsoe.com/gb/about/good-design を参照する。Apple が Rams の原則を採用基準としたと述べた資料は確認できていない。

| Rams の原則名 | Apple 側の対応 | 差異・注意 |
|-------------|--------------|-----------|
| Good design makes a product understandable | HIG の Simplicity・Onboarding | Rams は物の構造が語る。ソフトウェアは挙動とフィードバックに依存する |
| Good design is unobtrusive | Ive の道具観、HIG の Agency | 一致度が高い |
| Good design is honest | HIG の Responsibility | 設計原則と発表文の誇張（"magical" 等）は区別する（本 skill の分析） |
| Good design is thorough down to the last detail | HIG の Craft、Ive の "back of the drawer" | 一致度が高い |
| Good design is long-lasting | Ive は 2014 年に、本当に単純で良い仕事をすれば製品は長く残ると期待すると述べた（要旨） | 修理性・買い替えとの緊張がある（New Yorker 2015 の記者と iFixit の指摘） |
| Good design is as little design as possible | HIG は Simplicity isn’t minimalism と明言 | 対応より差異を見る。Ive も 2011 年に、散らかりを除くだけでは意味のない製品になると書いた |

### Apple 流の失敗パターン（再生産しない）

レビューでは、次の失敗を自分の案が再生産していないか点検する。

1. 隠れたジェスチャーと見えないコントロール
   - 批判: Norman と Tog（2015）は、iOS で discoverability・feedback・recovery が欠けたと批判した。Tog（2014）は、スクロールバーからボタンまで不可視のコントロールが広がったことも問題とした。
   - 現状: 現行 HIG は、独自ジェスチャーを発見でき、重要操作の唯一の手段にならないものに限るよう求める（要旨）。ただし OS 自身の標準ジェスチャー（三本指スワイプ・シェイクによる Undo 等）との間にずれがあるという指摘は成り立つ（本 skill の分析）。
   - 点検: 重要操作に、見える別経路があるか。
2. 透明・半透明による可読性の低下（Liquid Glass）
   - 批判: NN/g（2025-10-10）は、透明な要素が内容を覆い、ナビゲーションを探させると評価した。記事は専門家による評論と読め、ユーザー調査の結果ではない可能性がある。
   - Apple の対応: WWDC25 で自らコンテンツ層への使用を戒め、WWDC26（2026-06-08）で透明度の調整手段などを追加した（報道経由。MacRumors）。
   - 点検: テキストが動く下地・暗い下地の上に載ったとき読めるか。アクセシビリティ設定頼みになっていないか（設定を知らない人には届かない）。
   - 引用（原文、NN/g 2025）: "One of the oldest findings in usability is that anything placed on top of something else becomes harder to see."
3. 見かけの単純さ
   - Tog は、売り場での印象を優先して実使用の生産性を損なったと批判した。見かけの単純さと実際の単純さを分ける。
4. 「直感的」の正体が学習済みの習慣
   - NN/g は、旧 iOS の隠れた検索パターンを、反復による習慣が発見性の欠如を補っていた例として挙げる。既存ユーザーが使えることは、初見の人が分かることを意味しない。
5. 薄さ・外観の優先による実用の損失
   - butterfly キーボードについては、Apple が 2019-03 に一部のユーザーへ謝罪する声明を出した（MacRumors が転載した広報の声明。報道経由）。薄さ優先との因果づけは iFixit 等の批判側の解釈である。
   - Mac Pro（2013）は、Federighi が 2017 年に、熱設計上の制約へ自ら入り込んだ面があったと認めた。同じ記事で彼は、形状から始めたのではなく性能目標から始めたとも述べた（要旨。英語原文は sources に記載）。形状・放熱・拡張性の兼ね合いを、レビューで問う。
6. 「近づけるだけ」の前提が見えない
   - AirDrop や Quick Start のサポート文書には、近接・Wi-Fi / Bluetooth・OS 要件・相手の承認・失敗時の再起動という前提と回復手順がある。簡潔な体験には、失敗時の回復経路が別に要る。

#### Apple の失敗とは断定しない一般的なリスク観点（本 skill の分析）

- 固定の物理キーを、動的な表示で置き換える設計: 見えない・覚えにくい・既存の手の記憶を壊す、といったリスクがありうる。Touch Bar を連想させる題材だが、Touch Bar の経緯・評価は一次未確認で、Apple の失敗として扱わない。
