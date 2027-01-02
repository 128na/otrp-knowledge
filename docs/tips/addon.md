# アドオン制作

> 関連する wiki: [OTRP-Home](https://github.com/teamhimeh/simutrans/wiki/OTRP-Home)、[編成反転時用画像について](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%99%82%E7%94%A8%E7%94%BB%E5%83%8F%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6-Image-for-Reversing)、[編成反転機能](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-%E9%80%A3%E7%B5%90%E8%A6%AA%E5%AD%90%E9%96%A2%E4%BF%82%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-reverse-convoy---reverse-convoy-coupling)、[斜めタイル停留所・勾配タイル停留所について](https://github.com/teamhimeh/simutrans/wiki/%E6%96%9C%E3%82%81%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%83%BB%E5%8B%BE%E9%85%8D%E3%82%BF%E3%82%A4%E3%83%AB%E5%81%9C%E7%95%99%E6%89%80%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

アドオン制作者向けに、dat のキー、画像の決まり、pak と makeobj について、wiki に載っていない（または wiki より新しい）内容をまとめます。OTRP v64_1_1 の内容に、v65 の分を足しています。ゲームを動かしての確認はしていません。

<!-- 確かめた場所: PR とリリースノートの記述を v63_4 のソースと照合（2026-11-21）。v64 系の項は v64_1_1 のソースとリリースノートで確認（2026-12-17）。dat のキーの項は本家の `*_writer.cc` を各項のタグで確認。今の動きだけに書き直すときに、v64_1_1 のソースで一部を読み直した（2026-12-22）。 -->

## 車両の画像

### 反転時用画像（Reverse）の表示ルール

反転した編成の画像を pak 側で用意できます。使い方とサンプルは wiki にあります。ここでは、wiki に無い画像選択の優先順位と読み込みの条件を補います。

- 用意するもの: 貨物 `Obj=goods` / `Name=Reverse` の pak（ほかの数値はダミーで任意）。車両側は `freightimagetype[n]` に `Reverse` を足し、反転時用画像を `FreightImage[n][direc]` として積載画像と同じ形式で書きます。画像の向きは変えなくてかまいません（反転の処理は本体が共通で行います）。`freightimagetype` を 1 つ以上持つ車両でだけ働きます。
- 空車で反転しているとき: `freightimagetype[n]=Reverse` の画像を表示します。無ければ `EmptyImage` です。
- 積載して反転しているとき: `Reverse` の画像を表示します（積んでいる貨物の画像より優先します）。無ければ、積んでいる貨物に当たる `freightimagetype` の積載画像、それも無ければ 1 番目の積載画像（`FreightImage[0]`）、どれも無ければ `EmptyImage` です。
- `freightimagetype` に指定した貨物の pak が無くても XREF エラーになりません。`freight` に指定した貨物の pak が無いとエラーになります。積載画像の数に対して `freightimagetype[n]` が足りないと、makeobj が致命的エラーで止まります。

### バスの折り返し時の横向き画像

道路車両が逆向きに出発するとき（バスのバス停での折り返し）、一瞬だけ横向きの画像を挟んで転回を見せます。

- 働くのは、連結のない 1 両編成の道路車両だけです。
- 横向き画像を出す長さは、1 タイルの 1/32 です。
- 横向き画像のための dat のキーはありません。車両がもともと持っている方向別の画像（`EmptyImage[…]`・`FreightImage[…]` の各方向）のうち、進行方向と直角の向きのものを使います。反転時用画像（`Reverse`）や積載の状態も、ふだんの表示と同じ規則で選ばれます。
- 中継点での折り返しで出るかは、確かめていません。

<!-- 確かめた場所: v64_1_1 の `simconvoi.cc`（`set_sideways_image` を呼ぶ条件）、`vehicle/simvehicle.cc` の `road_vehicle_t::set_sideways_image`、`vehicle/simvehicle.h` の `turned_length`（2026-12-22） -->

### 路線のラインカラーを車両の塗装に使う

路線のラインカラーで、車両画像のプレイヤーカラー 1 に当たる部分を置き換えられます。

- 置き換わるのはプレイヤーカラー 1（0x8000〜0x8007）の部分だけです。プレイヤーカラー 2（0x8008〜0x800F）は、車両の持ち主の会社の色で描かれます。半透明のプレイヤーカラーも、1 と 2 に分けて同じ扱いになります。
- 路線に属している編成の車両に使われます。路線に属さない編成は、持ち主の会社の色になります。
- プレイヤーカラーを含まない画像は、ラインカラーの影響を受けません。
- ラインカラーの選択肢は 56 色です。

### 長さ 16（1 タイル）を超える車両

車両の長さが 16 を超えても運行できます。

- 駅発車時の在線確認では、車両の長さに応じて探索するタイル数が変わります。
- 連結のときは、連結待ちの編成側の車両の長さに応じて、探索するタイル数が変わります。長さの確認は、前後の 2 両です。
- 入庫・車庫への転送・撤去で予約の解除漏れが起きないことは、作者が確認しています。
- dat の車両の長さ `length` は 1/16 タイル単位で、省略すると 8（半タイル）です。

在線確認・予約・連結の細部は、ソースでは確かめていません。

## 停留所・信号・分岐器の画像

### 勾配タイル停留所の dims と設置の制限

勾配タイルに置ける停留所の画像番号と `dims` は、wiki の「斜めタイル停留所・勾配タイル停留所について」にあります。ここでは、wiki に無い設置の制限を補います。

- `dims` の 3 つ目（画像の向きの数）が 48 以下のアドオンは、勾配タイルに設置できません（「Stops on slope require a slope-capable descriptor!」のエラーになります）。
- 勾配に対応するのは、`dims` の 3 つ目が 80 または 112 のアドオンです。画像は 0〜47 番が平らなタイル、48〜63 番が北・西向きの単坂、64〜79 番が南・東向きの単坂、80〜95 番が北・西向きの急坂、96〜111 番が南・東向きの急坂です。
- `dims` が 80 のアドオンは急坂用の画像を持たないので、緩坂・急坂のどちらでも単坂用の画像を勾配タイルに置きます。112 のアドオンは、急坂に急坂用の画像を使います。
- 勾配タイルに置いたあとでアドオンを上書きした場合は、適当な画像を置きます。
- ホーム長は 1 マスを 1.000 として計算します。
- 橋の上にも置けます（地平側・ランプ側とも）。橋を壊すと、ランプ部も撤去されます。
- 孤立した 1 マスの坂道の way にも置けます。置いたあとで way を延ばすこともできます。
- 隣のホームの向きが設置時に反映されない点は、この機能の追加時には未解決とされていました（勾配・地平を問いません）。今も起きるかは確かめていません。

橋の上への設置は、ソースでは確かめていません。

<!-- 確かめた場所: 隣のホームの向きは #607 の作者のチェックリストで未チェック。 -->

### 1 マスの斜めタイル停留所のホーム長と、古い pak の緩急坂

- 1 マスだけの斜めタイル停留所のホーム長は、[停留所・会社間のネットワーク](/spec/halt-company-network)の「斜めタイル・勾配タイルの停留所（追加分）」にあります。
- 緩急坂が導入される前のアドオンや、古い makeobj で作った pak（リリースノートでは 112.3 以前用）も、緩坂・急坂の両方に設置できます。way のアドオンでは、単坂用の画像（`imageup`）しか無く急坂用の画像（`imageup2`）が無い pak は、急坂にも単坂用の画像を使います。ほかのアドオン種別の扱いは、ソースでは確かめていません。

wiki「斜めタイル停留所・勾配タイル停留所について」の、端のタイルが斜めタイルだと有効長が半分になるという記述は、1 マスだけの斜めタイル停留所には当てはまりません（今は 1 マス分です）。

### 信号・道路標識の画像の Front/Back を反転する設定

信号・道路標識の画像の Front/Back を入れ替える設定があります。pak128.japan のように、信号がもともと左側に描かれている pak で、描画の前後関係を正しくするためのものです。

- 設定の場所は「高度な設定」と simuconf.tab です。simuconf.tab のキー名は、信号が `signal_reverse_front_back`、道路標識が `roadsign_reverse_front_back` です（どちらも 0 か 1、既定は 0）。
- 前面用の画像を明示していない信号・標識すべての Front/Back を一括で入れ替えます。右側通行用と左側通行用の信号は共存できません。道路標識の設定は、状態が切り替わる道路の交通信号機には効きません。
- dat の `no_foreground=1`（背景側だけに描く）のアドオンは、この設定に関係なく常に背景側に描きます。
- 画像の前後を dat で明示している信号・標識（前面用の画像を持ち、1 つの向きだけを示すもの）は、この設定で入れ替えません。前面用の画像の dat のキー（`frontimage`）は、次の項にあります。

### 斜め方向の信号画像

makeobj 60.12 で追加された、斜め方向の信号画像を使えます。

- 斜めタイルでは、way に diagonal の設定が無くても、信号が斜めに表示されます。斜めかどうかは way の画像の有無ではなく、カーブの形と隣のタイルとのつながりで決まります。
- 直角のカーブのタイルでは通常用の画像、直線のタイルでは直線用の画像を使います。
- 斜め画像を持たない信号アドオンは、斜めのタイルでも通常の画像で表示されます。
- 信号アドオンには、通常の画像のほかに、斜め用・前面用・前面斜め用、および左側通行用のそれぞれの画像リスト（計 7 種）を任意で付けられます。斜め用のリストは、1 つの向きにつき、その向きが現れうる 2 種類のカーブごとに 1 枚ずつ（通常の 2 倍）の画像を持ちます。足りない画像は、より一般的な画像に順に切り替わります。

**dat のキー（本家 125.0 以降の makeobj）:** 通常の画像（`image[…]`）のあとに、次の任意の画像リストを書きます。

| リスト | dat のキー | 枚数の決まり |
|---|---|---|
| 斜め | `diagonal[n]` または `diagonal[n][0]` | 通常の画像の 2 倍 |
| 前面 | `frontimage[n]` または `frontimage[向き][0]`（向き式は状態 1 つの標識だけ。複数の状態を持つ信号は番号式） | 通常の画像と同じ |
| 前面の斜め | `frontdiagonal[n][0]` または `frontdiagonal[n]` | 通常の画像の 2 倍 |
| 左側通行用の通常 | `image[向き][1]` | 通常の画像と同じ |
| 左側通行用の斜め | `diagonal[n][1]` | 通常の画像の 2 倍 |
| 左側通行用の前面 | `frontimage[向き][1]` | 通常の画像と同じ |
| 左側通行用の前面の斜め | `frontdiagonal[n][1]` | 通常の画像の 2 倍 |

- 番号式（`[n]`）は 0 から数え、4 の倍数の枚数でなければ makeobj が止まります（上限は 32 枚）。向きの名前は、通常の標識・信号が `n`・`s`・`w`・`e`、交通信号機（`image[ne][0]` を書く信号）がさらに `nw`・`se`・`sw`・`ne`、私有道路が `ns`・`ew` です。
- 枚数が上の決まりと合わないリストは、makeobj が致命的エラーで止まります。
- 左側通行用の 4 種は、信号でも私有道路でもなく、`image[ne][0]` も書いていない（＝普通の道路標識の）ときだけ書けます。
- OTRP に同梱の makeobj は、これらのキーを書けません。本家 125.0 以降の makeobj で pak を作ります。
- 斜め用の画像の並び順（どのスロットがどのカーブか）は、ソースでは確かめていません。実際の pak を使った動作の確認もしていません。

<!-- 確かめた場所: 本家の `roadsign_writer.cc`。コミット `7d212b8ace`（2026-08-28、「diagonal, front and drive-on-left image lists」）で入り、タグ 125.0・125.0.1 にある。124.5 には無い（2026-12-17）。OTRP の `roadsign_reader.cc` はリストを子ノードの数で判断する。roadsign の node の版は本家が 6（124.5 から不変）で OTRP も読める。OTRP 内の makeobj は版 5 を書く。OTRP の確認は `f201998164`（v64_1_1 のタグ）の `descriptor/writer/roadsign_writer.cc` と `makeobj/`。 -->

### 分岐器の画像の固定と自動選択

分岐点（T 字・十字）のタイル情報ダイアログから、分岐器の画像を自動選択に任せず固定できます。

- 画像を固定できるのは、switch 画像（way の画像リストの分岐器の画像）を持つアドオンの分岐点だけです。鉄道・路面軌道・モノレール・リニア・道路・運河・航空の way で使えます。タイルに way が 2 本あるとき（道路と路面軌道など）は、way ごとに選択肢の一覧が出ます。
- 選択肢（アドオンに画像がある選択肢だけが出ます）:
  - 「自動」（既定）、「標準」
  - T 字: 「北（右上）へ分岐」「東（右下）へ分岐」「南（左下）へ分岐」「西（左上）へ分岐」
  - 十字: 「十字（左右が直進）」「十字（上下が直進）」
  - way の画像に拡張（ex）の分岐器画像（26 枚を超える画像）があるときは、さらに「Y字分岐（北寄り・右上）」「Y字分岐（東寄り・右下）」「Y字分岐（南寄り・左下）」「Y字分岐（西寄り・左上）」と「複線渡り線 A」「複線渡り線 B」
- 固定した選択は way ごとに保存され、画像の再計算・季節の切り替え・マップの回転でも保たれます。分岐の形が変わるか、分岐でなくなると「自動」に戻ります。保存したときと違う pak で画像が無くなっていたときも「自動」に戻ります。
- 変更はツール（[`general_tool[57]`](/tips/tools-ui)）を通るので、ネットワークゲームでも使えます。固定できるのは、自分か公共の way だけです。
- 自動選択の規則は、waytype によらず同じです。
  - T 字で、分岐側の隣がカーブ（向き合う T 字を含む）→ switch 1/2（画像 16〜25）。
  - T 字で、本線の両側の隣がどちらも分岐から離れるカーブ → Y 字分岐（26〜29。ex 画像があるときだけ）。
  - 十字で、向かい合う隣が同じ側にカーブ → three-way（31〜34。ex 画像があるときだけ）。
  - それ以外は標準。平行する道路の十字も標準画像です。画像 29 は Y 字分岐としてだけ使います。
- 架線（wayobj）は、下の way と同じ番号の画像を使います（なければ標準画像）。
- 車両が通れる向きは変わらず、画像だけが変わります。
- 既知の制限（PR の記述で、ソースでは確かめていません）: 十字の「複線渡り線 A/B」は、自動選択が使わない画像（35/30）を指します。three-way（31〜34）の画像は固定できません。
- OTRP に同梱の makeobj は、`nsew2`（26 枚目）までのキーしか持たないので、ex の分岐器画像を書けません。ex 用の dat のキーは、確かめていません。

ゲームでは確かめていません。

<!-- 確かめた場所: v64_1_1 の `gui/ground_info.cc`、`boden/wege/weg.cc`（`finish_rd`）・`weg.h`、`descriptor/way_desc.h`、`tool_set_switch_image_t::work` の `is_deletable`、`ja.OTRP.tab`、PR #816 の本文、リリースノート v64（2026-12-17）。`descriptor/writer/way_writer.cc` のキーの一覧（2026-12-22）。 -->

## 建物・産業・way の dat

### 貨物の種類の上限

アドオン（pak）の貨物の種類は、最大 1023 です。読み込んだ貨物がこれを超えると、致命的エラーで止まります。

<!-- 確かめた場所: v64_1_1 の `goods_manager.h` の `MAX_GOODS_COUNT`、`goods_manager_t::successfully_loaded`（2026-12-17） -->

### 年代設定と未登場アドオンの建設（`prohibit_too_new`）

年代設定（timeline）が有効のとき、プレイヤー会社は、まだ登場年になっていない way・橋・トンネルなどのアドオンを建設できません（既定）。公共事業は年代設定を無視して建設できます。設定は、高度な設定または `simuconf.tab` の `prohibit_too_new`（既定 true）です。詳しくは[設定項目](/tips/settings)にあります。年代の設定（intro / retire）を持たせたアドオンを試すときは、公共事業で建てるか、この設定を切ります。

### 建物の上空の高さ制限（makeobj 60.12）

建物アドオンに、許可する上空の高さ（height clearance）を設定できます。

- 高さ制限より低い高架線は、建物の上に建設できません（制限と同じ高さなら建設できます）。
- 建物を建てるときは、真上から高さ制限の段数までの間に高架や橋があると建設できません。この確認は、手動の建設だけでなく、市・産業の自動配置にも入ります（詳しくは [way のページ](/spec/way)の「建物の上空の高さ制限」）。
- 設定していないアドオンは、建物の全タイル・全配置の画像のうち一番高いものから自動で算出します（pak に入っている画像の元の位置・幅から算出します）。1 つの建物に 1 つの値で、タイルごとの値ではありません。
- pak の中では 1 バイトの値で、255 が「設定なし」です。
- **dat のキーは `height_clearance`**（整数、既定 255＝設定なし）です。本家 125.0 以降の makeobj が書きます。OTRP に同梱の makeobj は書けません。

<!-- 確かめた場所: 本家の `building_writer.cc` の `obj.get_int("height_clearance", 255)`（コメントは「height clearance needed above; if not set, take from tile images」）。タグ 125.0・125.0.1 と master（`1e15227a8c`）にあり、124.5 には無い。値の単位は writer のコードからは分からない（本文の説明は OTRP のソースと PR による）。OTRP の `descriptor/writer/building_writer.cc`（`f201998164`）にこのキーは無い（2026-12-17）。 -->

### way・橋の `clip_below`（makeobj 60.9）

表示設定「高架下の道の描画を省略（Clip below elevated ways）」で「アドオンの設定を使用」を選んだときに参照される、way と橋の設定です（ほかの選択肢は「省略しない」「全て省略」です）。

- **dat のキーは `clip_below`**（0 か 1。範囲外の値は 0〜1 に丸められます）。1 のとき、高架の下の地面の描画を省略します。
- 既定は、way が 1 です。橋は、電力線の橋（`waytype=powerline`）以外が 1、電力線の橋は 0 です。
- この値を持たない古い pak は、電力線以外を「省略する」扱いになります。
- OTRP に同梱の makeobj は、このキーを書けません。本家の makeobj（60.9 以降）で pak を作ります。

<!-- 確かめた場所: 本家の `way_writer.cc` と `bridge_writer.cc` の `obj.get_int_clamped("clip_below", …, 0, 1)`。タグ 124.5・125.0・125.0.1 と master（`1e15227a8c`）にある。way の node の版は 8、橋は 11（OTRP の `way_reader.cc`・`bridge_reader.cc` も同じ版を読む）。OTRP の `descriptor/writer/way_writer.cc`・`bridge_writer.cc`（`f201998164`）にこのキーは無い（2026-12-17）。 -->

### 産業の発電所フラグ（makeobj 60.11）

産業に、発電所かどうかのフラグを持たせられます。

- **dat のキーは `electricity_producer`**（既定 `0xFF`＝255＝指定なし）です。pak の中では 1 バイトで、0＝発電所でない、1＝発電所、255＝指定なしです。
- 指定なし（255）の pak と、このフラグを持たない古い pak は、産業名の末尾が `kraftwerk` か `Power Plant` のものを発電所とみなします（wiki の OTRP-Home にある方法です）。フラグを明示した産業は、名前に関係なくフラグのとおりに扱われます。
- OTRP に同梱の makeobj は、このキーを書けません。本家の makeobj で pak を作ります。

<!-- 確かめた場所: 本家の `factory_writer.cc` の `obj.get_int("electricity_producer", 0xFF)`。タグ 124.5・125.0・125.0.1 と master（`1e15227a8c`）にある。OTRP の `descriptor/writer/factory_writer.cc`（`f201998164`）にこのキーは無い（2026-12-17）。 -->

### 路面軌道属性の wayobj・roadsign は鉄道属性に読み替える

路面軌道（`tram_track`）属性の wayobj と roadsign のアドオンは、pak の読み込み時に鉄道（`track`）属性へ上書きされます。路面軌道のままだと経路の計算ができず、設置できないか、連続して設置するとクラッシュするためです。

### 併用軌道（tram_wt）を他の軌道の上に敷設する

併用軌道（`tram_wt`）は、モノレール・ナローゲージなど他の軌道の上に敷設できます。トンネル内にも敷設できます（本家には無い、OTRP 独自の点です）。詳しくは[道路・線路・電化・航送・航空](/spec/way)のページにあります。

この項はソースでは確かめていません。

## 地面の飾り・動く飾り（groundobj・movingobj）

### `distributionweight=0` は自動で出ない

dat の `distributionweight`（省略すると 3）を 0 にした `groundobj`・`movingobj` は、地図を作るときに自動では置かれません。リリースノートは `weight=0` と書いていますが、dat のキーは `distributionweight` です。

また、`groundobj` は、その地形（平地・坂）の絵がどの季節にも無ければ、その地形には自動で置きません。

<!-- 確かめた場所: v65 のタグの `obj/groundobj.cc` の `random_groundobj_for_climate`、`vehicle/movingobj.cc` の `random_movingobj_for_climate`、`descriptor/writer/groundobj_writer.cc`（2027-01-02）。PR #884。 -->

### 名前を変えた・消した pak

セーブデータにある名前が pak に無く、`compat.tab` にも無い `groundobj`・`movingobj` は、読み込むと消えて、足りないアドオンの一覧に出ます。別の物に化けることはありません。**消えた状態で上書き保存すると戻りません。**名前を変えるときは、`compat.tab` に旧名と新名を書けば引き継げます。滑走路・誘導路の名前も、道路や線路と同じく `compat.tab` で引き継げます。

<!-- 確かめた場所: v65 のタグの `obj/groundobj.cc`・`vehicle/movingobj.cc` の `rdwr`、`boden/wege/runway.cc`（2027-01-02）。PR #882・#883・#885。 -->

## pak と makeobj の版

wiki の OTRP-Home にある standard 用の pak（makeobj 60.9）と extended 用の pak のほか、OTRP v64_1_1 は次の pak も読めます。

- makeobj 60.11 の pak（産業の発電所フラグ）。
- makeobj 60.12（125.0 相当）の pak。60.12 が増やした機能のうち OTRP が使えるのは、建物の height clearance と、斜め方向の信号画像です。
- 本家 124.3.1 の makeobj で作った pak。本家 124.3.1 の pakset の既定のインストール先（Windows は `C:\ProgramData\Simutrans`）にある pakset は、フォルダを動かさずに読めます。

extended 用の pak は読めますが、extended の機能は使えません。

dat の cost と maintenance は sint64 で、uint16 を超える値を書けます。値を使う側がすべて対応しているかは、確かめていません。

OTRP に同梱の makeobj は、バージョン表示が 60.5 で、`clip_below`・`height_clearance`・`electricity_producer`・信号の `diagonal`・`frontimage`・`frontdiagonal` を pak に書けません。これらを使うアドオンは、本家の makeobj で作ります。

本体は、makeobj のバージョン番号ではなく、pak の中の各部品の形式の版番号で読み分けます。makeobj の版と部品の版番号の対応は、[互換性とバージョン](/spec/compatibility)の「makeobj の版と読める pak」にあります。

<!-- 確かめた場所: `simversion.h` の `MAKEOBJ_VERSION "60.5"`（v64_1_1、2026-12-22）。OTRP の `descriptor/writer/`（`f201998164`、2026-12-17）。部品の版の対応は互換性のページ（2026-12-18）。 -->

## 使っていないアドオンの確認

マップで使っていないアドオンの一覧を、ロードの完了時に表示できます。読み込みの画面の「未使用アドオンリストを表示」にチェックを入れて読み込むと、読み込みが終わったところで「未使用アドオン」のウィンドウが開きます。ウィンドウの「Copy as CSV」ボタンで、アドオン名と種類の一覧（`name,type` の 2 列）を CSV としてコピーできます。pak に入れたアドオンが実際に使われているかを調べるのに使えます。

- 種類は、建物（Building）・車両（Vehicle）・way（Way）・橋（Bridge）・トンネル（Tunnel）・way に付くもの（Wayobj）・信号と標識（Roadsign）・産業（Factory）です。
- 使われているかどうかは、今のマップにある way・建物・橋・トンネル・way に付くもの・信号と標識・編成の車両・産業を調べて決めます。

## 変更履歴

日付は、その版のリリース日です。

- v65（2026-12-30）
  - `distributionweight=0` の地面の飾り・動く飾りが自動で置かれる不具合を修正。地形に絵の無い地面の飾りも置かないように（[#884](https://github.com/teamhimeh/simutrans/pull/884)）
  - pak に無い名前の動く飾りが、読み込むと別の物に化ける不具合を修正。消して一覧に出すように（[#885](https://github.com/teamhimeh/simutrans/pull/885)）
- v64_3_1（2026-12-29）
  - 8 向きの絵を持つ、正方形で 2 タイル以上の市内建築物が、新しく建つときに道のない側を向くことがある不具合を修正（[#881](https://github.com/teamhimeh/simutrans/pull/881)）
  - pak に無い名前の地面の飾りが、読み込むと別の物に化ける不具合を修正（[#882](https://github.com/teamhimeh/simutrans/pull/882)）
  - 滑走路・誘導路の読み込みでも `compat.tab` を使うように（[#883](https://github.com/teamhimeh/simutrans/pull/883)）
- v64_3（2026-12-29、プレリリース）
  - 街の建物を向きのある画像で作っている場合、道のある側を向かないことがある不具合を修正（建て替え: [#856](https://github.com/teamhimeh/simutrans/pull/856)、[#858](https://github.com/teamhimeh/simutrans/pull/858)、斜めの隣にだけ道がある新築: [#859](https://github.com/teamhimeh/simutrans/pull/859)）。すでに建っている建物は、建て替わるまで向きが変わりません
- v64_2（2026-12-23、プレリリース）
  - 斜め・坂の駅の、隣とつながるときのホームの側と端の絵を修正（[#853](https://github.com/teamhimeh/simutrans/pull/853)、[#850](https://github.com/teamhimeh/simutrans/pull/850)）。ホームの側の決め方は、縦型の斜めのビット 3 が 0 の画像を北東側に描く前提です。逆（南西側）に描いた pak は、まっすぐな駅とのつながりが合わなくなります。前に建てた駅は、撤去して建て直すまで変わりません
  - 閉じた斜めの絵（`diagonal[close1]`・`diagonal[close2]`）を持つ way の、階段状の端の曲がりが斜めの絵に（[#844](https://github.com/teamhimeh/simutrans/pull/844)）
  - 8 向き以上のランドマーク・記念碑・市役所などが、地図を回すと別の向きの絵になる不具合を修正（[#854](https://github.com/teamhimeh/simutrans/pull/854)）。前の版で回してから保存したマップの向きは戻りません
  - speedbonus.tab の `air=` の行が読まれるように（[#846](https://github.com/teamhimeh/simutrans/pull/846)）。`air_wt=` の行は読まれなくなります。年代設定が有効なとき、飛行機の運賃の基準が変わります
  - pak の読み込みが途中で失敗すると、ファイル名つきの警告をログに出すように（`-debug` か `-log` を付けたとき）（[#843](https://github.com/teamhimeh/simutrans/pull/843)）
- v64_1（2026-12-04）
  - 建物の高さ制限の確認が、市・産業の自動配置にも入るように（[#828](https://github.com/teamhimeh/simutrans/pull/828)）
  - 高さ制限の自動算出値が、画面なしと画面ありの実行で違う不具合を修正（[#833](https://github.com/teamhimeh/simutrans/pull/833)）
- v64（2026-11-23）
  - 分岐器の画像を固定できるように。固定は way ごとに 1 バイト保存するため、セーブデータは v64 形式に（[#816](https://github.com/teamhimeh/simutrans/pull/816)）
  - 分岐器の自動選択の規則を、鉄道（KUTA 版）の規則にそろえて waytype 共通に。道路だけの規則（複数車線の交差で T 字の switch 2 画像を出す）は廃止。十字の内部の画像補正（東隣が北西のカーブのときだけの渡り線の自動選択）は廃止。狭軌・モノレール・リニアは、列車の予約時だけでなく隣の形にも従って switch 画像を出し、画像があれば Y 字分岐・three-way も使うように。道路・運河・航空は、T 字で分岐側の隣がカーブなら switch 1/2 を出すように（[#816](https://github.com/teamhimeh/simutrans/pull/816)）
  - 貨物の種類の上限を 1023 に。貨物の数を持つ保存項目が 2 バイトになり、セーブデータは v64 形式に（[#779](https://github.com/teamhimeh/simutrans/pull/779)）
  - 未登場アドオンの建設を禁じる `prohibit_too_new` を追加（[#817](https://github.com/teamhimeh/simutrans/pull/817)）
- v63_3（2026-11-12）
  - 斜め方向の信号画像に対応（[#809](https://github.com/teamhimeh/simutrans/pull/809)）
- v62_4_1（2026-10-24）
  - 建物の上空の高さ制限（height clearance）を追加（[#696](https://github.com/teamhimeh/simutrans/pull/696)）
- v62_3（2026-10-18）
  - makeobj 60.12 の pak を読めるように（[#771](https://github.com/teamhimeh/simutrans/pull/771)）
- v60_0_1（2026-08-24）
  - 橋の `clip_below` を正しく読めず pak の読み込みに失敗する不具合を修正。リリースノートは「makeobj 60.11 の一部の pak が読めない不具合」、PR のコメントは makeobj 60.9 で作った高架・橋で確認したと書いています（[#695](https://github.com/teamhimeh/simutrans/pull/695)）
- v58_0_2（2026-07-20）
  - 孤立した 1 マスの坂道の way にも、勾配タイル停留所を置けるように（[#661](https://github.com/teamhimeh/simutrans/pull/661)）
- v57_0_1（2026-07-11）
  - 勾配タイル停留所を追加（[#607](https://github.com/teamhimeh/simutrans/pull/607)）
- v55_9（2026-06-27）
  - makeobj 60.11 の産業の発電所フラグに対応（[#566](https://github.com/teamhimeh/simutrans/pull/566)）
- v55_2_1（2026-05-19）
  - 路線のラインカラーを車両の塗装に使えるように（[#491](https://github.com/teamhimeh/simutrans/pull/491)）
- v55_0_3（2026-05-13）
  - 車両の長さが 16 を超えても安全に運行できるように。駅発車時の予約区間の設定方法も修正（[#494](https://github.com/teamhimeh/simutrans/pull/494)）
  - バスの横向き画像の表示時間が出発方向で違う不具合を修正（[#477](https://github.com/teamhimeh/simutrans/pull/477)）
  - 信号・道路標識の画像の Front/Back を反転する設定を追加（[#490](https://github.com/teamhimeh/simutrans/pull/490)）
- v54_0_1（2026-05-04）
  - バスの折り返し時の横向き画像を追加（[#463](https://github.com/teamhimeh/simutrans/pull/463)）
  - makeobj 60.9 のアドオンを読めるように。「高架下の道の描画を省略」の表示設定を追加（[#455](https://github.com/teamhimeh/simutrans/pull/455)）
  - extended 用の pak を読めるように（[#464](https://github.com/teamhimeh/simutrans/pull/464)）
  - 生産できる発電所を追加（[#470](https://github.com/teamhimeh/simutrans/pull/470)、[#480](https://github.com/teamhimeh/simutrans/pull/480)）。名前の末尾で指定する方法は v54 からです
- v53（2026-03-31）
  - ラインカラーの選択肢を 28 色増やして 56 色に（[#438](https://github.com/teamhimeh/simutrans/pull/438)）
- v52_1（2026-03-14）
  - 使っていないアドオンの一覧を追加（[#414](https://github.com/teamhimeh/simutrans/pull/414)）
  - 本家 124.3.1 の pakset の既定のインストール先を読めるように（[#411](https://github.com/teamhimeh/simutrans/pull/411)）
- v50_5（2026-01-27）
  - 1 マスの斜めタイル停留所のホーム長を変更（[#313](https://github.com/teamhimeh/simutrans/pull/313)）
  - 古い pak を緩坂・急坂の両方に設置できるように（[#316](https://github.com/teamhimeh/simutrans/pull/316)）
- v50（2026-01-04）
  - 路面軌道属性の wayobj・roadsign を鉄道属性に読み替えるように（[#248](https://github.com/teamhimeh/simutrans/pull/248)）
- v48（2025-12-14）
  - 空車で反転しているときに積載画像が出る不具合を修正（[#223](https://github.com/teamhimeh/simutrans/pull/223)）
- v44_5（2025-07-21）
  - 反転時用画像に対応（[#100](https://github.com/teamhimeh/simutrans/pull/100)）
- v44_4（2025-07-10）
  - 併用軌道を他の軌道の上に敷設できるように。本家 124.3.1 までの変更の移植（[#94](https://github.com/teamhimeh/simutrans/pull/94)）
  - 本家 124.3.1 の makeobj の pak を読めるように。dat の cost と maintenance を sint64 に（[#86](https://github.com/teamhimeh/simutrans/pull/86)）
