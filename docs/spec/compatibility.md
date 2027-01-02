# 互換性とバージョン

> 関連する wiki: [OTRP-Home](https://github.com/teamhimeh/simutrans/wiki/OTRP-Home)、[編成反転機能-連結親子関係反転機能](https://github.com/teamhimeh/simutrans/wiki/%E7%B7%A8%E6%88%90%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-%E9%80%A3%E7%B5%90%E8%A6%AA%E5%AD%90%E9%96%A2%E4%BF%82%E5%8F%8D%E8%BB%A2%E6%A9%9F%E8%83%BD-reverse-convoy---reverse-convoy-coupling)、[所要時間ベース旅客経路探索について](https://github.com/teamhimeh/simutrans/wiki/%E6%89%80%E8%A6%81%E6%99%82%E9%96%93%E3%83%99%E3%83%BC%E3%82%B9%E6%97%85%E5%AE%A2%E7%B5%8C%E8%B7%AF%E6%8E%A2%E7%B4%A2%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)、[OTRP-Releases-(v31‐v35)](https://github.com/teamhimeh/simutrans/wiki/OTRP-Releases-(v31%E2%80%90v35))

本家（standard）のセーブデータ・pak・makeobj をどの版まで読めるか、OTRP のセーブを旧版形式で保存できるか、ネットワークゲームの互換性、配布バイナリの形態についての補足です。OTRP v64_1_1 の内容に、v65 で変わった所を反映しています。ゲームを動かしての確認はしていません。版ごとの主な変更の一覧は「リリースの早見表」を参照してください。

<!-- 確かめた場所: PR とリリースノートの記述を v63_4 のソースと照合（2026-11-21）。v64 系の項は v64_1_1 のソース・リリースノート・wiki（2026-12-12 時点）で確認（2026-12-17）。今の動きだけに書き直すときに、配布物の名前などを v64_1_1 のソースで読み直した（2026-12-22）。 -->

## 本家のセーブデータ・pak の読み込み

### 本家セーブデータの読込範囲と保存

本家のセーブデータは、standard 125.0.1 まで読めます。書き出しは本家 122 形式（「Readable by standard」）で、本家の新しい形式では書き出せません。

本家の版と、保存するセーブ版の対応は次のとおりです。

| 本家の版 | 保存するセーブ版 |
|---|---|
| 124.3.1 | 0.124.3 |
| 124.4、124.4.1 | 0.124.4 |
| 124.5 | 0.124.5 |
| 125.0 | 0.125.5 |
| 125.0.1（125.0.2 Nightly も同じ） | 0.125.6（OTRP が読める上限そのもの） |

<!-- 確かめた場所: セーブ版は `SIM_SAVE_MINOR`。125.0.2 Nightly は `master` の `1e15227a8c`。 -->

- OTRP の上限は 125.6 です。セーブ版がこれより大きいときだけ読み込みを断ります。比べているのは版の数字だけで、中身の形式は見ません。
- 本家も、自分の版より新しいセーブ版を断ります。本家が 125.6 より新しいセーブ版を出したら、OTRP の上限を上げるまで読めません。
- 124.5・125.0 のセーブを OTRP で実際に読んで動くかは確かめていません（版の数字で断られないことまでしか見ていません）。本家 125.0.1 のセーブを実際に読んだ確認は、リリースノートの記述によります。
- 本家 124.3.1 までの読み込みについて、v51 のリリースノートは「保存はできません。一部情報は互換性が無いため失われます」と書いています。
- 124.3.1 の読み込みでは、仕様が変わった一部の変数はデータを破棄するか OTRP 用のデータに変換します。動作確認は、産業・市あり、列車走行中の 124.3.1 データで行われています。
- 本家形式の 125.6 より新しいセーブデータと、OTRP の版が本体の版（v65 では 65）より新しいセーブデータは読み込まず、「互換性が無いため、ロードできません。」と表示します。
- 本家が保存した `settings.xml`（設定ファイル）は OTRP では読めず、起動時に削除されます。
- Windows などではシステムフォントを読むので、`font` フォルダを無効にした Win11 でも起動できます（124.3.1 の環境のまま OTRP を起動できます）。指定のフォントが読めないときはシステムのフォント、それも無ければ内蔵フォントの順に試します。
- 124.3.1 の既定の pakset インストール先（Windows は `C:\ProgramData\Simutrans`）の pakset も読めます。

wiki の OTRP-Home は「v51 では 124.3.1 の pakset・セーブのロードに対応」までで、124.4 と 125.0.1 への対応は載っていません。

<!-- 確かめた場所: 本家 `simutrans/simutrans` の各タグの `src/simutrans/simversion.h`、OTRP の各タグの `simversion.h`（`SIM_LOADABLE_MAJOR`・`SIM_LOADABLE_MINOR`）と `dataobj/loadsave.cc` の `rd_open`（2026-12-18）。本家の `rd_open` は `SIM_VERSION_MAJOR`×1000＋`SIM_SERVER_MINOR` と比べる。OTRP の版の上限は v63_4・v64_1_1 のソースで確認（2026-12-17）。OTRP の版の数字（`OTRP_VERSION_MAJOR`）はセーブ形式が変わるときに上げる（v63_5 は 63、v64・v64_1・v64_1_1 は 64）。125.0 のセーブについては、pak の 60.12 を読める v62_3 の上限は取り直していない。v54_0_1 と v63_0_1 の間の版の上限は確かめていない。 -->

### 電力単価の入力単位

電力単価の入力値は「1クレジットを得られる kw」です（本家と同じ単位）。以前の単位（1MW あたりのクレジット）の値は、OTRP v51〜v53 のセーブを読むときだけ読み替えて使います。

### makeobj の版と読める pak

読めるアドオンは次のとおりです。

- dat の cost と maintenance は sint64 整数型です（standard 124.3.1 用の最新 makeobj で作った pak を読めます）。
- makeobj 60.9・60.11・60.12（125.0 相当）のアドオンを読めます。
- Extended 用の pak ファイルは読み込めるだけで、Extended の拡張機能は使えません。

本家の makeobj の版と、それが書く部品の版番号は次のとおりです。

| makeobj の版（本家） | 本家のタグ | 部品の版番号が上がった物 |
|---|---|---|
| 60.8 | 124.3.1 | way 7、bridge 10、vehicle 12、building 11、factory 5（基準） |
| 60.9 | 124.4 | way 8（`clip_below`）、bridge 11（`clip_below`）、vehicle 13（`loading_time` が uint16 から uint32 になった） |
| 60.10 | 124.4.1 | 変更なし |
| 60.11 | 124.5 | factory 6（`electricity_producer`） |
| 60.12 | 125.0・125.0.1 | building 12（`height_clearance` を追加し、旧 `gtyp` の項目を外した）。roadsign は版 6 のまま、斜め・前面などの画像リストを子ノードとして追加 |

- 版番号が変わっていないのは、roadsign（6）、tunnel（6）、way_obj（2）ほかです。ただし中身が同じとは限りません（125.0 の way・way_obj の writer は、版番号を上げないまま斜めの画像を追加しています）。
- makeobj のバージョン番号は、pak の読み込みでは照合されず、部品ごとの版番号で読み分けます。
- 古い読み込み側は、60.12 の roadsign に増えた画像を無視するとされています（確かめていません）。

<!-- 確かめた場所: `MAKEOBJ_VERSION`（OTRP は `60.5`。makeobj が表示する文字列だけに使う）。読み込みが見るのは pak の先頭の `COMPILER_VERSION_CODE`（`0.1.3exp`。本家 125.0.1 も同じ値）。roadsign の画像リストを末尾の子ノードにした話は本家のコミット `7d212b8ace`。 -->

OTRP がそれぞれを読めるようになった版は、頁末の「変更履歴」にあります。

60.9 以降で追加された機能:

- `clip_below`: 表示設定の「高架下の道の描画を省略(Clip below elevated ways)」で「省略しない」「全て省略」「アドオンの設定を使用」を選べます。アドオン側の設定は way と橋が持ちます。pak128 Nightly 2026-04-04（124.4 用）が読めることを作者が確認しています。
- 建物の `height clearance`: 建物アドオンに上空の高さ制限を設定できます。建設の判定は[道路・線路のページ](/spec/way)の「建物の上空の高さ制限」を参照してください。
- 斜め信号画像: 斜めタイルでは、way に diagonal の設定がなくても信号が斜めに表示されます。直角のカーブタイルと直線タイルは通常の画像です（way に diagonal の設定がない場合の表示は、作者が確認しています）。
- 産業の発電所フラグ: pak ファイル側で設定できます。フラグが設定されていない（旧来の）産業は、wiki にあるとおり産業名の末尾が `kraftwerk` か `Power Plant` であれば発電所として扱います。dat のキーは `electricity_producer` です（詳しくは[アドオン制作](/tips/addon)）。

OTRP のソースに含まれる makeobj は、`clip_below`・`height clearance`・斜めの信号画像・発電所フラグを pak に書き出せません。これらを使うアドオンは、本家の新しい makeobj で作ります。dat のキーは[アドオン制作](/tips/addon)にあります。

wiki の OTRP-Home は「v54 以降は makeobj 60.9 の pak と Extended 用 pak を読める」までで、60.11・60.12 は載っていません。

<!-- 確かめた場所: 本家の各タグの `src/simutrans/descriptor/writer/*_writer.cc` の `write_version`、OTRP の各タグの `descriptor/reader/*_reader.cc` の分岐の最大値（2026-12-18）。調べた OTRP のタグは v44_4・v53_0_2・v54_0_1・v55_8・v55_9・v60_0_1・v62_2・v62_3・v62_4_1・v63_3・v63_4。`MAKEOBJ_VERSION` は `simversion.h` と `makeobj.cc`、pak の読み込みは `obj_reader.cc` の `read_file`（v64_1_1）。way 8 と vehicle 13 の読む順の食い違いは、v54_0_1 と v60_0_1 の reader の差分を見た範囲では見つかっていない。dat のキー `electricity_producer` は本家の `factory_writer.cc`（2026-12-17）。 -->

### 古い pak・アドオンの扱い

- 路面軌道（`tram_track`）属性の wayobj と roadsign のアドオンは、pak 読み込み時に鉄道（`track`）属性に読み替えます。
- 緩急坂の導入前のアドオンや、古い makeobj で作った pak（112.3 以前用）は、緩坂・急坂の両方に設置できます。

## OTRP のセーブデータと版の混用

### 旧版の形式で保存する

OTRP のセーブは、保存時に選んで、少し前の版の形式で保存できます。

- 戻せるのは v54 までです。v55 以降に追加された機能の情報は保存されません。
- 選択肢は保存ウィンドウのコンボボックスにあります（上から「v65 (現在のバージョン)」、v64〜v54、最後に standard 用の「Readable by standard.」）。
- v65 形式で保存したデータは、v64 以前の OTRP では読めません。v64 形式を選んで保存すれば、v64 でも読める形になります。
- v64 以前の形式で保存すると、次の物は保存されません。
  - 1 マスの 3 つ目・4 つ目の路面軌道（[道路・線路のページ](/spec/way)）。隣のマスの軌道の、その軌道へ向かうつながりも保存されません。
  - スケジュールの、積む量の重量の指定（[スケジュールのページ](/spec/schedule)）。
  - 市役所の「撤去禁止」（[都市・産業のページ](/spec/city-industry-map)）。
  - 自家用車の経路の設定と、走っている自家用車の目的地・経路（[同上](/spec/city-industry-map)）。
  - 駅で待っている客が、徒歩で乗り換えて来たかどうかの記録。
- v64 形式で保存したデータは、v63 以前の OTRP では読めません。v63 形式を選んで保存すれば、v63 以前でも読める形になります。v64 で次の変更が入りました。
  - way ごとに 1 バイト（固定した分岐器画像の選択）。分岐器の画像を何も固定していなくても入ります（PR 本文）。
  - 貨物の種類の数が 1 バイトから 2 バイトに（駅の「貨物カテゴリごとの一覧」の個数、編成一覧・駅一覧のフィルター）。貨物種類の上限を 1023 に広げたためです。
  - 設定 `prohibit_too_new`（v63 以前のデータを読むときは既定の true）。
- 表示設定の `prohibit_one_tile_way` と `always_allow_closed_diagonal` はセーブデータに入らず、クライアントの設定ファイル（`settings.xml`）に書かれます。
- 上の変更のどれが v63 形式での保存に影響するかはソースから読んだだけで、実際に v63 形式で保存して v63 で開く確認はしていません。
- v54 形式で保存すると、抑止の情報は破棄されます（抑止中の編成は、旧版にもある別の状態に置き換えて保存されます）。
- v55_6_1 以降の版では、自分より新しい版のセーブデータを開こうとすると、「互換性が無いため、ロードできません。」の警告が出て読み込まれません。新しい版の `settings.xml` はスキップされ、既定値で起動します。作者が linux SDL2 版で確認しています。

wiki の OTRP-Home は「Readable by standard」だけで、v54 形式などでの保存は載っていません。

<!-- v65 形式の追加は、v65 のタグの `get_OTRP_version()>=65` の分岐（`boden/grund.cc` の `rdwr`、`dataobj/schedule.cc`、`simcity.cc`、`dataobj/settings.cc`、`vehicle/simroadtraffic.cc`）と `gui/loadsave_frame.cc`（2027-01-02）。 -->

<!-- 確かめた場所: コンボボックスは `gui/loadsave_frame.cc` と `ja.OTRP.tab` の「v%d (現在のバージョン)」、v64 形式の変更は v64_1_1 の `get_OTRP_version()>=64` の分岐（`weg.cc`、`simhalt.cc`、`convoi_frame.cc`、`halt_list_frame.cc`、`settings.cc`）、表示設定の保存先は `env_t::rdwr`・`simmain.cc`（2026-12-17）。PR #816 の本文。 -->

### 会社数 63 社と旧版での保存

会社数の上限は 63 社（有効な番号は 0〜62）です。

- 16 番目以降の会社がある状態で、v58 以前の形式（v54〜v58、または standard 用）を選んで保存する場合: ローカルでは、それらの会社が会社 0 に統合されます（取り消せません）。統合する前に、SHIFT を押しながらもう一度保存ボタンを押す確認があります（作者が確認しています）。
- 追加した会社を含むセーブの保存・ロードは、v58 以降で確認されています。
- ネットワークモードで 16 番目以降の会社がある状態では、古い形式を選んでも「プレイヤーが16社以上存在するため、選択した古い形式では保存できません。代わりに現在の形式で保存します。」と表示され、現在の形式で保存されます。16 番目以降の会社が無ければ、ネットワークモードでも古い形式で保存できます。
- `nettool` は 15 より大きい会社に対応しています。
- ロードしたファイルのプレイヤーカラーが不正なら、ロード時に上書きします。
- v62 以前のデータをロードするときは、会社ごとの編成数を数え直します。

### 旧版で保存すると読めなくなる機能

- 同じ waytype の重ならない斜めタイルを同じタイルに 2 種類置いたマップは、古い版で保存すると「踏切アドオン不足」でセーブデータが読めなくなります。
- 編成・路線・駅の最大数は、32 ビット整数の範囲です。

この項はソースでは確かめていません。

### v51 で保存したデータ

v51 で保存したデータは、ネットワークモードとローカルモードで共用できません。v51 で保存したときと同じモードでロードし、その後いまの版で保存すれば、どちらのモードでも使えます。

<!-- 確かめた場所: v63_4 のソースでは、v51 のデータはネットワークモードでロードするときだけゲーム速度を読み、v52 以降のデータはモードに関係なく読み書きする。 -->

### 反転編成のオフセット

`reverse_base_offset`（反転編成の描画オフセット）は、サーバーとの同期のためセーブデータにも常に記録します。

- ロード時は原則として `simuconf.tab` の値を使います。ネットワークのクライアントとして接続するときだけ、サーバー側（セーブ側）の値に同期します。
- この値を持たない旧セーブも読めます。

### pak の貨物を増減したときの経路探索の設定

所要時間ベース経路検索の貨物ごとのフラグは、オンの貨物の名前で保存します。

- 記録済みの貨物が pak に無い場合は、その設定は無効になります。新しく追加された貨物は、フラグが初期化され所要時間ベースになりません（`false`）。
- v55 以前で保存したセーブは並び順で読み込むので、貨物を増減して読み込むと入れ替わることがあります。

wiki「所要時間ベース旅客経路探索について」の「v55_10 以前は貨物アドオンの追加・削除でセーブの経路データが入れ替わる」という既知の不具合は、v56 以降で保存したセーブでは直っています。

## ネットワークゲーム（NS）の互換性

- OTRP の版が違う相手には、サーバー一覧から参加できません。一覧の「リビジョン:」（OTRP のバージョン）が自分の版と違うと赤く表示され、「ゲームに参加」ボタンが押せなくなります（相手のリビジョンが不明のときは一致とみなします）。
- `-load net:サーバー名` の引数で接続するときも pakset を比較し、違えば接続しません。
- 16 番目以降の会社がある場合の保存は、上の「会社数 63 社と旧版での保存」を参照してください。

道路・線路などの建設ツールは `default_param` で渡します。形式は `"way_name,overtaking_mode,street_flag,height_offset,vehicle_offset,allow_closed_diagonal,prohibit_one_tile_way,keep_height"` の 8 項目です。

- 読む側は、`way_name` に続く 4 項目があれば読み、足りない末尾の項目は古い形式として既定の値（斜めの併設はオフ、1 マス way は許可、高架は地面に沿う）にします。
- `prohibit_one_tile_way` は、建設ツールを送るクライアントの表示設定を載せて、全クライアントが同じ建設結果になるようにするためのものです。
- 版違いの相手とは、項目の増減のためではなく、リビジョンの食い違いで参加できません。項目の増減で版違いの接続の挙動が実際にどう変わるかは、ネットワークでは確かめていません。

<!-- 確かめた場所: `simtool.cc` の `tool_build_way_t::get_default_param` と `init`、`simtool.h` のコメント。v63_4・v64・v64_1・v64_1_1 のタグのソース（2026-12-17）。 -->

## 配布バイナリ

GitHub のリリースにある配布物は、Windows 版（GDI）、Linux 版、Mac 版です。ファイル名にはタグ名が付きます（`sim-WinGDI64-OTRPv65.exe.zip`、`sim-linux-OTRPv65.zip`、`sim-mac-OTRPv65.app.zip` の形）。

- Windows 版は、v65 からライブラリが mingw64 から UCRT64 に変わりました。リリースノートは、Windows 10 以降は問題ないと思われるが、Windows 8.1 以前の利用者は注意、と書いています。8.1 以前で動くかは確かめていません。

- Mac 版は Apple Silicon（arm64）向けで、Intel Mac 向けのビルドはありません。
- Mac 版は `.app` bundle 形式で、必要なライブラリ（SDL3・FreeType・libpng など）を中に同梱します。
- Mac 版は notarization に対応しています。以前必要だった `xattr -dr com.apple.quarantine <app>` の手順が要らなくなったかは、実機では確かめていません。

wiki の OTRP-Releases-(v31‐v35) の「Universal binary、Homebrew でのライブラリのインストールが必要」は古い記述です。OTRP-Home の Mac の項（xattr の手順）は 2026-12-12 に削除されました。理由は書かれていません（notarization 対応で不要になったと推測されます）。

<!-- 確かめた場所: v64_1_1 の `.github/workflows/otrp-windows-64.yml`・`otrp-ubuntu.yml`・`otrp-macos.yml`、`.github/build-mac.sh`・`package-mac-app.sh`（2026-12-22）。配布物の一覧は `gh release view`（v64_1_1〜v65）、UCRT64 は v65 のリリースノート（2027-01-02）。wiki の OTRP-Home は 2026-12-17 の時点で Mac の項が無い。 -->

## 変更履歴

日付は、その版のリリース日です。

- v65（2026-12-30）
  - セーブデータが v65 形式に。v64 以前の版では読めません（[#820](https://github.com/teamhimeh/simutrans/pull/820)、[#827](https://github.com/teamhimeh/simutrans/pull/827)、[#831](https://github.com/teamhimeh/simutrans/pull/831)、[#836](https://github.com/teamhimeh/simutrans/pull/836)、[#840](https://github.com/teamhimeh/simutrans/pull/840)）
  - Windows 版のライブラリを mingw64 から UCRT64 に（[#888](https://github.com/teamhimeh/simutrans/pull/888)）
- v64_1（2026-12-04）
  - 建設ツールの `default_param` に `keep_height` を追加（[#826](https://github.com/teamhimeh/simutrans/pull/826)）
- v64（2026-11-23）
  - セーブデータが v64 形式に。v63 以前の版では読めません（v63_5 までは v63 形式）（[#779](https://github.com/teamhimeh/simutrans/pull/779)、[#816](https://github.com/teamhimeh/simutrans/pull/816)、[#817](https://github.com/teamhimeh/simutrans/pull/817)）
  - 建設ツールの `default_param` に `prohibit_one_tile_way` を追加し、6 項目から 7 項目に（[#817](https://github.com/teamhimeh/simutrans/pull/817)）
- v63_3（2026-11-12）
  - makeobj 60.12 の斜め方向の信号画像に対応（[#809](https://github.com/teamhimeh/simutrans/pull/809)）
  - Mac 版が notarization に対応（[#807](https://github.com/teamhimeh/simutrans/pull/807)、[#808](https://github.com/teamhimeh/simutrans/pull/808)）
- v63_0_1（2026-11-03）
  - 本家 125.0.1 のセーブの読み込みに対応。124.5・125.0 のセーブ版も、版の数字で断られなくなります（[#770](https://github.com/teamhimeh/simutrans/pull/770)）
  - 譲渡や会社合併で編成数が更新されていなかったため、v62 以前のデータのロード時に数え直すように（[#769](https://github.com/teamhimeh/simutrans/pull/769)）
- v62_5_1（2026-10-31）
  - 同じタイルに複数の編成がいる状態で保存すると、ロード時にクラッシュしてセーブデータが読めなくなる不具合を修正（[#794](https://github.com/teamhimeh/simutrans/pull/794)）
- v62_4_2（2026-10-25）
  - v62_4_1 は「表示設定」ウィンドウを開くとクラッシュするため、この版を使います
- v62_4_1（2026-10-24）
  - makeobj 60.12 で追加された建物の `height clearance` を有効化（[#696](https://github.com/teamhimeh/simutrans/pull/696)）
- v62_3（2026-10-18）
  - makeobj 60.12（125.0 相当。building 12、roadsign の画像リスト）のアドオンの読み込みに対応（[#771](https://github.com/teamhimeh/simutrans/pull/771)）
  - 63 社目などの会社番号が大きい会社でプレイヤーカラーが不正な値になり、色の変更ウィンドウでクラッシュする不具合を修正（[#773](https://github.com/teamhimeh/simutrans/pull/773)）
- v62_2（2026-10-12）
  - `nettool` を 15 より大きい会社に対応させ、パスワードの設定・解除ができない不具合を修正。必要なら `nettool` をソースからビルドし直します（[#759](https://github.com/teamhimeh/simutrans/pull/759)）
- v62_1（2026-10-11）
  - `-load net:` の引数で接続するときに pakset の比較をせずアクセスできた不具合を修正（[#755](https://github.com/teamhimeh/simutrans/pull/755)）
- v62_0_3（2026-09-26）
  - 同じ waytype の斜めタイルを 2 種類置く機能を追加（この機能を使うと、古い版での保存に制限があります）（[#738](https://github.com/teamhimeh/simutrans/pull/738)）
- v61_0_4（2026-09-16）
  - v61_0_2 には一部不具合があるため、この版を使います（v61_0_3 は無限ループの修正）
- v60_1_1（2026-09-05）
  - SDL3 ビルドに対応。Mac のみ配布（[#716](https://github.com/teamhimeh/simutrans/pull/716)）
- v60_0_1（2026-08-24）
  - 60.11 の一部の pak が読めない不具合を修正。v54_0_1〜v55_9 は bridge 11 の `clip_below` と `number_of_seasons` を読む順が本家の writer と逆で、橋の `clip_below` を読めませんでした（[#695](https://github.com/teamhimeh/simutrans/pull/695)）
- v59_0_2（2026-08-11）
  - 会社数の上限を 63 社に。パスワード解除や駅の接続会社の記録などを 64 ビットの値に拡張（[#613](https://github.com/teamhimeh/simutrans/pull/613)、[#691](https://github.com/teamhimeh/simutrans/pull/691)）
- v58_2（2026-07-23）
  - v58_0_2 と v58_1 には線路予約の不具合があるため、この版を使います
- v56（2026-07-08）
  - `reverse_base_offset` をセーブデータに記録して同期するように（[#599](https://github.com/teamhimeh/simutrans/pull/599)）
  - 所要時間ベース経路検索の貨物ごとのフラグを貨物名で保存するように。以前は並び順のまま保存していて、pak の貨物を増減すると設定がずれました（[#634](https://github.com/teamhimeh/simutrans/pull/634)）
- v55_10（2026-06-30）
  - Mac 版を `.app` bundle 形式に戻す。初回のみ `xattr -dr com.apple.quarantine <app>` を実行（リリースノートと、当時の wiki の記載）
- v55_9（2026-06-27）
  - makeobj 60.11 のアドオン（factory 6。産業の発電所フラグ）に対応（[#566](https://github.com/teamhimeh/simutrans/pull/566)）
- v55_6_1（2026-06-07）
  - 抑止状態の編成がいる状態で v54 形式で保存するとデータが壊れる不具合を修正（[#559](https://github.com/teamhimeh/simutrans/pull/559)）
  - 新しい版で作ったマップを終了したあとに古い版を起動する、または古い版で新しいセーブをロードすると fatal error になる不具合を修正（[#560](https://github.com/teamhimeh/simutrans/pull/560)）
  - v53〜v55_3 で起きる、ロード時に信号の予約区間が不正に読み込まれる不具合を修正
- v55_3（2026-05-29）
  - 旧版（v54 まで）の形式での保存に対応（[#535](https://github.com/teamhimeh/simutrans/pull/535)）
- v55_0_3（2026-05-13）
  - 編成・路線・駅の最大数を 65534 から 32 ビット整数の範囲に引き上げ
  - 建設ツールを `default_param` で渡すように。ネットワークパケットの形式が変わり、異なる版の間では接続できません（PR 本文。[#486](https://github.com/teamhimeh/simutrans/pull/486)）
- v54_0_1（2026-05-04）
  - 本家 124.4 のセーブの読み込みに対応
  - 電力単価の入力単位を変更（[#454](https://github.com/teamhimeh/simutrans/pull/454)、[#482](https://github.com/teamhimeh/simutrans/pull/482)。セーブできなかった不具合の修正は [#476](https://github.com/teamhimeh/simutrans/pull/476)）
  - makeobj 60.9 のアドオン（way 8、bridge 11、vehicle 13。`clip_below` など）と Extended 用の pak に対応。これより前の v54 のタグで読めたという指摘もありますが、確かめていません。bridge の `clip_below` を正しく読めるのは v60_0_1 からです（[#455](https://github.com/teamhimeh/simutrans/pull/455)、[#464](https://github.com/teamhimeh/simutrans/pull/464)）
  - v54 の仮リリース版はセーブデータが破損する場合があるため、この版以降を使います
- v53_0_2（2026-04-04）
  - v53 はバグが多数報告されているため、この版を使います
- v52_1（2026-03-14）
  - 124.3.1 の既定の pakset インストール先の pakset を読めるように
- v52（2026-02-26）
  - v51 のデータがネットワークモードとローカルモードで共用できない不具合に対応。ゲーム速度の読み書きが実行モードに依存し、ネットワークモードで保存したデータを非ネットワークモードで読むと 5 バイトずれて壊れていました。ローカルモードでもゲーム速度が保存されるようになりました（[#378](https://github.com/teamhimeh/simutrans/pull/378)）
- v51_1_1（2026-02-07）
  - v51_1 には致命的な不具合があるため、この版を使います
- v51_1（2026-02-06）
  - Windows などでシステムフォントを読むように（[#347](https://github.com/teamhimeh/simutrans/pull/347)）
- v51（2026-01-31）
  - 本家 124.3.1 までのセーブの読み込みに対応（[#305](https://github.com/teamhimeh/simutrans/pull/305)）
- v50_5（2026-01-27）
  - 緩急坂の導入前の pak を、緩坂・急坂の両方に設置できるように（[#316](https://github.com/teamhimeh/simutrans/pull/316)）
- v50（2026-01-04）
  - 路面軌道属性の wayobj・roadsign を鉄道属性に読み替えるように。以前は route 計算ができず、設置できない・連続設置でクラッシュする不具合がありました（[#248](https://github.com/teamhimeh/simutrans/pull/248)）
- v47_1（2025-11-29）
  - Mac 版の権限を修正
  - 配布物のファイル名にタグ名が付くように（[#207](https://github.com/teamhimeh/simutrans/pull/207)）
- v47（2025-11-22）
  - ネットワークゲームで OTRP のバージョン違いを警告するように。リビジョン番号を OTRP のバージョンに（[#202](https://github.com/teamhimeh/simutrans/pull/202)）
- v46（2025-10-25）
  - 道路の属性「建物を接道しない」を追加。セーブデータは既存変数の空きビットを使うため互換、ネットワークは下位の版と互換性なし（PR 本文）（[#186](https://github.com/teamhimeh/simutrans/pull/186)）
  - Mac 版は Apple Silicon Mac だけで動作するように（[#182](https://github.com/teamhimeh/simutrans/pull/182)）
- v44_4（2025-07-10）
  - 調べた版のうち、makeobj 60.8（way 7、bridge 10、vehicle 12、building 11、factory 5）の部品を読める最初の版
  - dat の cost と maintenance を sint64 に（[#86](https://github.com/teamhimeh/simutrans/pull/86)）
- v40_1_1（2024-10-05）
  - Mac 版を、x86_64・arm64 両対応でライブラリを静的リンクした生の実行ファイルに。App bundle にすると Sequoia で起動できなくなるためで、Homebrew でのライブラリのインストールは不要になりました
- v40_1（2024-08-16）
  - Mac 版を app bundle 形式に（notarization なし。初回は右クリックから開く）
