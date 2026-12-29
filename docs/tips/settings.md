# 設定項目

> 関連する wiki: [OTRP-Home](https://github.com/teamhimeh/simutrans/wiki/OTRP-Home)、[航送機能](https://github.com/teamhimeh/simutrans/wiki/%E8%88%AA%E9%80%81%E6%A9%9F%E8%83%BD)、[所要時間ベース旅客経路探索について](https://github.com/teamhimeh/simutrans/wiki/%E6%89%80%E8%A6%81%E6%99%82%E9%96%93%E3%83%99%E3%83%BC%E3%82%B9%E6%97%85%E5%AE%A2%E7%B5%8C%E8%B7%AF%E6%8E%A2%E7%B4%A2%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)、[編成反転機能](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-%E9%80%A3%E7%B5%90%E8%A6%AA%E5%AD%90%E9%96%A2%E4%BF%82%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-reverse-convoy---reverse-convoy-coupling)、[ツール定義](https://github.com/teamhimeh/simutrans/wiki/%E3%83%84%E3%83%BC%E3%83%AB%E5%AE%9A%E7%BE%A9)

simuconf.tab と「高度な設定」に OTRP が足した項目のうち、wiki の OTRP-Home の「設定項目」に載っていないものをまとめます。OTRP v64_1_1 の内容です。ゲームを動かしての確認はしていません。

<!-- 確かめた場所: PR とリリースノートの記述を v63_4 のソースと照合（2026-11-21）。v64 系の項は v64_1_1 のソースとリリースノートで確認（2026-12-17）。今の動きだけに書き直すときに、v64_1_1 の `dataobj/settings.cc`・`gui/settings_stats.cc` などで一部を読み直した（2026-12-22）。 -->

## simuconf.tab で指定する描画オフセット・画像の向き

### 車両反転時の描画オフセット（`reverse_base_offset_*`）

編成反転時の車両の画像位置のずれを、simuconf.tab で直します。方角ごとに 3 つの値を書きます。

- 書式は `{x_offset, y_offset, length_offset}` です。
- キーは 8 方向分で、`reverse_base_offset_` に `east`・`west`・`southeast`・`southwest`・`south`・`north`・`northeast`・`northwest` を付けます。
- 記述例は、`reverse_base_offset_east = 0, 0, 18`、`reverse_base_offset_west = 0, 2, 14` です。
- 書いていない方角（または値が 3 つ未満の方角）は `0, 0, 0` として扱います。
- 本体は同じ 3 要素を、車両の描画位置と連結位置の計算に使います。ネットワークゲームでの扱いは次の項のとおりです。
- 値はセーブデータにも記録しますが、ロード時は原則ローカルの simuconf.tab の値を使います。ネットワークゲームでクライアントとして接続するときだけ、サーバーの値を使います。

<!-- 確かめた場所: v64_1_1 の `dataobj/settings.cc`（2026-12-22） -->

### 左側通行・追い越しの基準オフセット（`driveleft_base_offset`、`overtaking_base_offset`）

simuconf.tab で設定できます。キーは `driveleft_base_offset_<方角>`（左側通行の基準）と `overtaking_base_offset_<方角>`（追い越しの基準）です。方角は `south`・`west`・`southwest`・`southeast`・`north`・`east`・`northeast`・`northwest` の 8 つで、値は `x, y` の 2 つです。

書いていない方角の既定値は、左側通行が x に 12、y に 6 を方角ごとの符号で掛けたものです。追い越しは、書かなければ同じ方角の左側通行の値になります。

### 全車両の画像オフセット

各 waytype について、画像のオフセット量を simuconf.tab で設定できます。画像上の過走を防ぐためのものです。キーは `vehicle_base_offset_<方角>[<waytype>]`（例: `vehicle_base_offset_east[track]`）で、方角は上の 8 つ、値は `x, y` の 2 つです。waytype は `road`・`track`・`water`・`monorail_track`・`maglev_track`・`tram_track`・`narrowgauge_track`・`air` などです。書かなければ 0 で、車両の描画位置にそのまま加算されます。

### 信号・道路標識の Front/Back を反転

信号・道路標識の画像の Front と Back を、高度な設定または simuconf.tab で入れ替えられます。信号が左側に描かれている pak128.japan などで、描画順が通常どおりになります。

- キーは、信号が `signal_reverse_front_back`、道路標識が `roadsign_reverse_front_back` です（どちらも既定は 0）。
- 前面用の画像を明示していない信号・標識すべての Front/Back を一括で入れ替えるので、右側通行用と左側通行用の信号は共存できません。前面用の画像を持ち、1 つの向きだけを示す信号・標識は、入れ替えません。道路標識の設定は、状態が切り替わる道路の交通信号機には効きません。

## 経済・成長・環境

### 旅客発生度（passenger factor）の小数対応

旅客発生度は小数部を持てます。整数部が `passenger_factor`（既定 16。高度な設定では 0〜16）、小数部が `passenger_factor_float`（0〜99 の整数で、1/100 刻み）です。どちらも simuconf.tab から読め、セーブデータにも保存されます。

### 電気の単価・積雪高度・維持費の倍率

| 項目 | キー名 | 設定場所 |
|---|---|---|
| 電気の単価（送電線の電力単価） | `cst_kw_per_credit`（既定 512、1〜10000。高度な設定では「収入1クレジット取得に必要な電力kw」） | 高度な設定・simuconf.tab |
| 冬季の積雪高度 | `winter_snowline`（既定 7。高度な設定での表示名は「積雪高度」） | 高度な設定のみ（simuconf.tab からは読まない） |
| 維持費の倍率 | `maintenance_cost_multiplier_way`（線路・道路）、`maintenance_cost_multiplier_overhead`（架線）、`running_cost_multiplier_vehicle`（車両の運行費）。いずれも 1〜250、既定 100 | 高度な設定・simuconf.tab |

- 維持費の倍率は、1 か月の長さを変えたときなどに経営の難易度を調整するためのものです。信号・道路標識や駅舎の維持費には掛かりません。
- 運行費の扱いは、[停留所・会社間のネットワーク](/spec/halt-company-network)の「維持費の倍率と、運行費の扱い」にあります。

### 航送の運賃の設定

- 航送される編成の積載物の運賃の一部（比率）を、航送する側が受け取ります。キーは `shipping_income_percentage`（0〜100、既定 0）です。0 のときは、運賃は全部、航送される側のものになります。
- 航送中の「通行料」は `toll_shipping_percentage`（0〜100）です。航送する側の編成の運行費（荷を積む側の車両の分）に対する比率で、航送中に 1 マス進むごとに、航送される編成の長さに応じて払います。他社の way を走る通行料（`toll_runningcost_percentage`）とは別の値にできます。`toll_shipping_percentage` を書かなければ `toll_runningcost_percentage` と同じ値になります（旧版のセーブも同じです）。
- 航送単価は waytype の組ごとに設定できます。キーは `revenue_<載せられる側>_shipped_by_<運ぶ側>`（例: `revenue_track_shipped_by_water`）です。載せられる側は `road`・`track`・`tram`・`monorail`・`maglev`・`narrowgauge`・`water`、運ぶ側はそれに `air` を足したものです。0〜1000000、既定 0（課金しない）です。
  - 額は「設定値 × 運んだ距離（マス）× 航送される編成の長さ（マス）÷ 100」クレジットです。運んだ距離は、乗せた駅から降ろした駅までの距離で、縦のマス数と横のマス数の足し算です（斜めに進んでも、縦と横を別々に数えるので 2 マス）。編成の長さは、連結している編成を全部足した長さです（車両 1 台が 1 マスとは限らず、車両ごとに決まっている長さの合計。16 で 1 マス）。端数は 1/100 クレジット未満を切り捨てます。
  - 例: `revenue_road_shipped_by_water = 50` で、長さ 2 マスの自動車の編成を船が 10 マス先まで運ぶと、50 × 10 × 2 ÷ 100 = 10 クレジットです。
  - 降ろしたときに、航送された編成の所有者が、航送した側の所有者へ払います。同じ会社どうしでは払いません（通行料も同じです）。お金は 3 種類あり、(1) 降ろしたときに 1 回払うこの運賃、(2) 航送中に 1 マスごとに払う通行料（`toll_shipping_percentage`）、(3) 積載物の運賃から航送する側が取る分（`shipping_income_percentage`）は、それぞれ別に加わります。
- いずれも、高度な設定と simuconf.tab の両方にあります。

### 送金欄とセント単位（`show_yen`）

会社間送金には、セント単位の入力欄があります。`show_yen` が有効なときは非表示で、入力額をそのまま処理します。`show_yen` は高度な設定と simuconf.tab から編集できます（作者はデバッグ用と書いています）。

### 年代設定と未登場アドオンの建設（`prohibit_too_new`）

年代設定（timeline）が有効のとき、プレイヤー会社が未登場のアドオンを建設できるかを決める設定です。

- `simuconf.tab` と高度な設定の `prohibit_too_new` です。既定は true（建設できない）です。セーブデータに保存されます（v63 以前のデータを読むときは true になります）。
- 対象は、リリースノートによると「線路、架線、駅、信号その他」です。ソースで確かめたのは、way・橋・トンネルの建設ツールが未登場のものを断ることと、建設ウィンドウで日付を指定する欄を隠すことです。架線・駅・信号などのツール側の判定は、個別には確かめていません。
- 公共事業プレイヤーは対象外で、年代設定を無視して建てられます。false にすると、way を含めて未登場のアドオンも建てられます。

<!-- 確かめた場所: v64_1_1 の `simtool.cc` の `is_buildable_by_timeline`、`gui/extend_edit.cc`（`infra_edit` などの建設ウィンドウ）（2026-12-17）。false の動きは PR #817 による。 -->

### `electricity_multiplier`（ゲームでは使われない）

`electricity_multiplier` は simuconf.tab から読み込まれ（0〜10000）、セーブデータにも保存されますが、ゲームの動作には使われません。高度な設定には出ません。

<!-- 確かめた場所: v64_1_1 の `dataobj/settings.cc`、`gui/settings_stats.cc`（入力欄はコメントアウト）（2026-12-22）。有効化して最大値を 10000 にする PR #763 は、2026-11-14 時点で未マージ。 -->

## 走行・加速・飛行

### 飛行高度の切り替え（`allow_higher_flight`）

飛行機の飛行高度を、本家準拠の固定高度 3 と、KUTA 準拠の速度依存の高高度飛行で切り替えます。既定は ON です。ON のときは最高速度に応じた高度（最高速度 ÷ 33 を 5〜30 に収めた値）で飛び、着陸に必要な距離はその高度より 2 短くなります。OFF のときは高度 3 で、着陸に必要な距離は高度と同じ（3）です。セーブデータには OTRP バージョン 51 以上で保存されます。

<!-- 確かめた場所: v64_1_1 の `vehicle/simvehicle.cc`、`dataobj/settings.cc`（2026-12-22） -->

### 過積載時の応荷重制御（`overloaded_acceleration`）

高度な設定にあります。simuconf.tab に `overloaded_acceleration=1` でも指定できます。セーブデータに保持され、既定は OFF です。

| 値 | 応荷重制御の重量 |
|---|---|
| OFF（既定） | 100% 満載相当 |
| ON | スケジュールの最大乗車率（例: 200%）を反映する。発車加速は OFF より低くなる |

スケジュールの「応荷重制御」が無効なら、この設定は加速に影響しません。

### 1 タイル当たりの距離と走行距離の記録

編成と路線の走行距離を、1 タイル当たりの距離の設定で記録し、グラフに表示します。1 タイル当たりの距離のキーは `tile_length`（直線 1 タイルの長さ、単位は m、既定 1000）で、高度な設定と simuconf.tab で設定できます。斜めタイルでは `diagonal_multiplier`（既定 724。直線を 1024 とした比）分を加算します。古いセーブデータで記録された走行データは補正されません（保存されているタイル数に現在の `tile_length` を掛けた値になります）。

### `speed_magnification`・`acceleration_magnification` の上限

この 2 つは 8 ビットの値で、255 が上限です。0 や未指定は 100 として扱います。値は翻訳テキストの項目として読まれます（simuconf.tab のキーではありません）。

<!-- 確かめた場所: v64_1_1 の `simconvoi.cc`（2026-12-22） -->

## 駅・経路・積載

### 駅の有効範囲（`station_coverage`）

- 駅の有効範囲は waytype ごとに設定できます。キーは `station_coverage[road]`・`station_coverage[track]`・`station_coverage[water]`・`station_coverage[monorail_track]`・`station_coverage[maglev_track]`・`station_coverage[tram_track]`・`station_coverage[narrowgauge_track]`・`station_coverage[air]` と、海上用の `station_coverage_water` です（いずれも 0〜64。`station_coverage[water]` は運河・港の地上部分、`station_coverage_water` は海上のタイルで、川は含みません）。
- `station_coverage` を書くと全部の既定値になり、個別のキーがあればそちらが優先されます。`station_coverage` は、高度な設定では 1〜64、simuconf.tab では 0〜64 で、既定は 2 です。
- 高度な設定の「change all」ボタンは、`station_coverage` の値を、各 waytype の欄と海上の欄すべてに一括で入れます。
- waytype ごとの値は、セーブデータには OTRP バージョン 63 以上で保存されます。

<!-- 確かめた場所: v64_1_1 の `dataobj/settings.cc`・`gui/settings_stats.cc`（2026-12-22） -->

### `first_come_first_serve` の意味

OFF でも、所要時間法を使う貨物カテゴリは FIFO で積載します。ON なら全カテゴリが FIFO です。OFF のとき、ルートコスト法のカテゴリは近い停留所順です。

wiki の OTRP-Home の「既定は無効、先に来た乗客から乗る」という説明は古く、OFF でも所要時間法のカテゴリは FIFO になります。

### 所要時間法の待機時間の設定（`base_waiting_ticks_for_*_convoi`）

所要時間ベース経路探索で、乗り換えに逆インセンティブを付ける設定です。1 乗車ごとに、この値が所要時間に加算されます。

- キーは `base_waiting_ticks_for_rail_convoi`、`base_waiting_ticks_for_road_convoi`、`base_waiting_ticks_for_ship_convoi`、`base_waiting_ticks_for_air_convoi` です。
- スケジュールごとに追加の待機時間（OTRP 時間単位）を設定すると、この値に加算されます。

### 徒歩連絡の設定（`transit_by_foot` ほか）

高度な設定で、徒歩連絡の ON/OFF と、徒歩連絡のルートコスト・所要時間を編集できます。キーは `transit_by_foot`、`foot_path_weight`、`foot_path_time_ticks` です。距離は最も近いタイル間で測り、1 タイル当たりの加算値を足して乗り換えの時間・コストにします。対象は旅客のみです。

<!-- 確かめた場所: キー名は v64_1_1 の `dataobj/settings.cc`・`gui/settings_stats.cc`（2026-12-22）。距離の測り方は PR #547 による。 -->

### 経路探索の最大ホップ数（`max_hops`）とルートキャッシュ

- `max_hops` は `0x7fffffff` まで設定できます。高度な設定の経路タブにあり、既定は 2000、simuconf.tab では 0 以上です。通常の探索と再探索のどちらも 32 ビットで扱われていて、上限は食い違いません。
- ルートキャッシュは設定で ON/OFF できます。キーは `use_route_cache`（高度な設定の経路タブでは「ルートキャッシュを使用」）で、simuconf.tab でも指定できます。既定は OFF です。

<!-- 確かめた場所: v64_1_1 の `dataobj/settings.cc`・`gui/settings_stats.cc`（2026-12-22）。ルートキャッシュの既定は #587 のレビューコメントとも合う。 -->

## 産業・会社・ネットワーク

### `crossconnect_factories` が ON のときは産業チェーンを切断できない

ON のときはゲームをリロードすると全産業がつながるので、産業網の切断（解除）はできません。

### 公共事業によるパスワード解除（`allow_unlock_by_public`）

`allow_unlock_by_public` が有効（高度な設定にあり、既定は有効）のとき、公共事業が全会社のパスワードを強制的に解除できます。simuconf.tab に `allow_unlock_by_public=0` と書くと、無効で開始できます。v57 より前のセーブは、互換のため「有効」として扱います。無効のとき、公共事業からのパスワード削除はできません。

- 開錠後にパスワードを削除する「Clear Password」ボタンがあります。
- ネットワークゲームでは、公共事業が開錠済みなら、パスワード付きの他会社を認証なしで代理操作できます。一人用では認証を求めます。この設定が効くのは、パスワードの設定・解除の部分です。

### 他社駅の上に高架線を引く（`allow_elevated_way_over_others_halt`）

キーは `allow_elevated_way_over_others_halt`（高度な設定の「他社駅直上に高架線を建設可」。既定は OFF）です。詳しくは[停留所・会社間のネットワーク](/spec/halt-company-network)の「他社の駅の上に高架線を引く設定」にあります。

### `servers.tab`（サーバー一覧）

pakset の `config` フォルダに `servers.tab` を置くと、その pakset からアクセスするサーバーを記録できます。書式は `display_name = address[:port]` です。`#` で始まる行はコメントです。

```
# Lines starting with # are comments
# Format: display_name = address[:port]
My Japan Server = myserver.example.com:13353
Local Test     = 192.168.1.1
```

- 接続画面のアドレス入力欄の内容は、閉じるときに `servers.tab` の末尾の `# last_server = 接続先` に保存され、開くと復元されます。保存済みの接続先やコメントは保持されます。復元だけでは接続・問い合わせはしません。リストに追加・削除するボタンはありません。起動オプションの `-ip` で接続先を指定したときは、そちらが優先されます。
- `-load net:` で接続したときは pakset のチェックを行い、異なる pakset でのアクセスを禁止できます。

## 表示・画面

### 「夜間は暗くする」を simuconf.tab に書く

「夜間は暗くする」フラグは、simuconf.tab に書けます。キーは `day_night_shift`（0 か 1）です。

### 高度な設定の `show_names`・`show_month` の最大値

- 高度な設定には `show_month`（0〜8）だけがあり、`show_names` の欄はありません。simuconf.tab での指定範囲は、`show_names` が 0〜31、`show_month` が 0〜8 です。
- `show_names=3` は駅名表示に貨物量（待機バー）を重ねたもの、`show_month=8` は日本式の日付（季節あり）で時刻を表示しないものです。

<!-- 確かめた場所: v64_1_1 の `dataobj/settings.cc`・`gui/settings_stats.cc`（2026-12-22）。値の意味は v63_4 のソースとの照合（2026-11-21）。 -->

### `menuconf.tab` の `icon_height` と Keybindings タブ

- `icon_height` でツールバーのアイコン描画サイズを指定します。既定は 32（指定が無ければテーマ側の値）で、0 はアイコン非表示モードです。指定できるのは 0〜64 で、64 を超える値は 64 になります。アイコン数が表示範囲を超えると、スクロールバーが付きます。
- 表示設定に「キーボードショートカット」（Keybindings。OTRP 用の訳ファイル `ja.OTRP.tab` の名前で、標準の `ja.tab` では「キー設定」）タブがあります。キー割り当てをゲーム内で変えると、該当のキー欄だけが pakset の `config/menuconf.tab` に保存されます。初めて開いた時点の menuconf.tab は同じフォルダの `menuconf.default.tab` に退避され、「初期設定に戻す」はこのファイルを使います（初期値は pakset 出荷時ではなく、初回表示時の値です）。pakset の config フォルダへの書き込み権限が必要です。
- 保存表記は `]`、`^A`、`+A`、`F15`、`SPACE`、`COMMA` などです。解除は空欄です。

## 変更履歴

日付は、その版のリリース日です。

- v64_3（2026-12-29、プレリリース）
  - ゲーム中に「高度な設定」の「Simuconf.tab」「Default.sve」ボタンを押すと、今のマップの大きさなどの値まで書き換わる不具合を修正（[#839](https://github.com/teamhimeh/simutrans/pull/839)）。v64_2 以前では、ゲーム中にこの 2 つのボタンを押さないでください
- v64（2026-11-23）
  - 未登場アドオンの建設を禁じる `prohibit_too_new` を追加。セーブデータは v64 形式に（[#817](https://github.com/teamhimeh/simutrans/pull/817)）
- v63_1_2（2026-11-05）
  - 高度な設定に、駅の有効範囲の「change all」ボタンを追加（[#800](https://github.com/teamhimeh/simutrans/pull/800)）
- v63_0_1（2026-11-03）
  - 駅の有効範囲を waytype ごとに設定できるように（[#791](https://github.com/teamhimeh/simutrans/pull/791)）
  - 航送単価を waytype ごとに設定できるように（[#774](https://github.com/teamhimeh/simutrans/pull/774)）
- v62_4_1（2026-10-24）
  - 接続先を `servers.tab` に保存・復元するように（[#758](https://github.com/teamhimeh/simutrans/pull/758)）
  - キー割り当てをゲーム内で変える Keybindings タブを追加（[#766](https://github.com/teamhimeh/simutrans/pull/766)）
- v62_1（2026-10-11）
  - `-load net:` で接続したときに pakset をチェックするように（[#755](https://github.com/teamhimeh/simutrans/pull/755)）
- v62_0_3（2026-09-26）
  - 航送の通行料を `toll_shipping_percentage` に分離。以前は他社の way の通行料と同じ `toll_runningcost_percentage` で決まっていました。`shipping_income_percentage` も追加（[#740](https://github.com/teamhimeh/simutrans/pull/740)）
- v61_0_2（2026-09-11）
  - 維持費の倍率を追加（[#724](https://github.com/teamhimeh/simutrans/pull/724)）
- v60_1_1（2026-09-05）
  - 会社間送金にセント単位の入力欄を追加（[#709](https://github.com/teamhimeh/simutrans/pull/709)）
- v60_0_1（2026-08-24）
  - 走行距離の記録を追加し、斜めタイルの加算を 1 タイル分から `diagonal_multiplier` 分に修正（[#699](https://github.com/teamhimeh/simutrans/pull/699)）
  - `icon_height` を追加（[#700](https://github.com/teamhimeh/simutrans/pull/700)）
- v58_0_2（2026-07-20）
  - 徒歩連絡を追加（[#547](https://github.com/teamhimeh/simutrans/pull/547)）
  - 高度な設定を開くだけで `show_names`（最大値が 3、本来は 31）と `show_month`（最大値が 7、本来は 8）の値が下がる不具合を修正（[#664](https://github.com/teamhimeh/simutrans/pull/664)）
- v57_0_1（2026-07-11）
  - `allow_unlock_by_public` と「Clear Password」ボタンを追加（[#615](https://github.com/teamhimeh/simutrans/pull/615)）
  - `overloaded_acceleration` を追加（[#593](https://github.com/teamhimeh/simutrans/pull/593)）
- v56（2026-07-08）
  - ネットワークゲームで `reverse_base_offset_*` が同期されない不具合を修正。値をセーブデータにも記録するように（[#599](https://github.com/teamhimeh/simutrans/pull/599)）
- v55_10（2026-06-30）
  - `first_come_first_serve` が OFF でも、所要時間法のカテゴリは FIFO に（[#621](https://github.com/teamhimeh/simutrans/pull/621)）
- v55_9（2026-06-27）
  - `max_hops` を `0x7fffffff` まで設定できるように（[#598](https://github.com/teamhimeh/simutrans/pull/598)）
- v55_3（2026-05-29）
  - `crossconnect_factories` が ON のときの産業網の切断を禁止（[#536](https://github.com/teamhimeh/simutrans/pull/536)）
- v55_0_3（2026-05-13）
  - 信号・道路標識の Front/Back の反転を追加（[#490](https://github.com/teamhimeh/simutrans/pull/490)）
- v54_0_1（2026-05-04）
  - `servers.tab` を追加（[#442](https://github.com/teamhimeh/simutrans/pull/442)）
  - ルートキャッシュの ON/OFF を追加（[#457](https://github.com/teamhimeh/simutrans/pull/457)）
  - `day_night_shift` を simuconf.tab に書けるように（[#458](https://github.com/teamhimeh/simutrans/pull/458)）
- v51（2026-01-31）
  - 電気の単価の設定（[#299](https://github.com/teamhimeh/simutrans/pull/299)）、全車両の画像オフセット（[#325](https://github.com/teamhimeh/simutrans/pull/325)）、`allow_higher_flight`（[#319](https://github.com/teamhimeh/simutrans/pull/319)）を追加
- v50_4（2026-01-24）
  - 冬季の積雪高度の設定（[#300](https://github.com/teamhimeh/simutrans/pull/300)）、左側通行・追い越しの基準オフセット（[#307](https://github.com/teamhimeh/simutrans/pull/307)）を追加
- v49（2025-12-29）
  - `speed_magnification`・`acceleration_magnification` に 256 以上を指定すると溢れる不具合を修正（[#237](https://github.com/teamhimeh/simutrans/pull/237)）
- v47（2025-11-22）
  - 旅客発生度の小数に対応（[#189](https://github.com/teamhimeh/simutrans/pull/189)）
- v44（2025-03-04）
  - 車両反転時の描画オフセットを追加（[#59](https://github.com/teamhimeh/simutrans/pull/59)）
- v41_1（2024-11-02）
  - 高度な設定の `station_coverage` の上限を 127 に引き上げ（今の上限は 64 です）
- v40（2024-07-25）
  - スケジュールごとの追加の待機時間を追加
- v38（2024-05-25）
  - `base_waiting_ticks_for_*_convoi` を追加
