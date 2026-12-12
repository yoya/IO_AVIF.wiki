[[Home]] > [[AVIF 形式|Format]]

# AVIF 形式

AVIF の画像ファイルがどう組み立てられているかを、段階を追って説明します。
AVIF は HEIF の仕組みに AV1 の画像を入れたものです。box の作りと item の仕組みは [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format)、property (ipco / ipma) や補助画像、グリッドは [HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) にあります。
このページは、AVIF に固有の部分 (ブランド、av1C、mdat の中の AV1 のデータ、透過) を扱います。
IO_AVIF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | AVIF の画像を使ったことがある人 | AVIF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ブランドとプロファイル、実際のバイト列、mdat の中の OBU、ダンプ |
| 3. 詳細 | パーサを書く・直す人 | av1C のビット配置、OBU のヘッダ、透過、box と property の全一覧、item の種類、補助画像、層を持つ画像、sato のトークン、特別な値 |
| 4. 実務 | 実際のファイルを扱う人 | 表示までの手順、プロファイルの違い、落とし穴、安全、仕様の版、脆弱性、道具、うんちく |

例に使うファイルは次の 2 つです。

| ファイル | 作り方 | 中身 |
|---|---|---|
| `alpha.avif` (511 バイト) | 透過のある 16x16 の PNG を avifenc (libavif 1.4.2) で変換 | カラーの画像と、透過の画像 |
| `bbb_4k.avif` (31605 バイト) | IO_AVIF の `avif-samples/` に入っているサンプル | 3840x2160 の画像と Exif |

# レベル 1: 入門

## AVIF とは

AVIF (AV1 Image File Format) は、AOMedia (Alliance for Open Media) が決めた画像のファイル形式です。
動画の符号化方式 AV1 で、1 枚の画像 (またはその列) を符号化し、HEIF の入れ物に入れます。仕様は公開されていて、今の版は v1.2.0 (2025 年 10 月) です。

HEIF との違いは、中の符号化方式 (HEVC でなく AV1) と、それに合わせた次のものです。

- ftyp のブランド: `avif` (画像)、`avis` (画像シーケンス)
- item の種類: `av01`
- 復号の設定の property: `av1C` (HEIF の hvcC に当たる)
- 透過の印: auxC の `urn:mpeg:mpegB:cicp:systems:auxiliary:alpha`

## 全体の形

![alpha.avif の全体の形](https://raw.githubusercontent.com/wiki/yoya/IO_AVIF/images/avif-overview.svg)

`alpha.avif` は、カラーの画像 (item 1) と、白黒で符号化した透過の画像 (item 2) の 2 つの item を持ちます。
item 2 は iref の `auxl` で item 1 を指し、auxC の URN で「透過」だと分かります。データはどちらも mdat の中です。

# レベル 2: 基礎

## ブランドで見分ける

| ブランド | 意味 |
|---|---|
| `avif` | 主の item が AV1 の画像 (か、それから作る派生画像) |
| `avis` | AV1 の画像シーケンスを持つ (moov の track、handler は `pict`) |
| `avio` | 主の item がイントラフレーム (他のフレームを参照しないフレーム) だけでできている |
| `MA1B` | Baseline プロファイル: AV1 の Main プロファイル、レベル 5.1 以下 |
| `MA1A` | Advanced プロファイル: 画像は AV1 の High プロファイル、レベル 6.0 以下 |
| `mif1` `miaf` | HEIF と MIAF の決まりにも従う ([HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format)) |

`alpha.avif` の先頭は次のとおりです。

```
00000000: 0000 0020 6674 7970 6176 6966 0000 0000  ... ftypavif....
00000010: 6176 6966 6d69 6631 6d69 6166 4d41 3141  avifmif1miafMA1A
```

ブランドは `avif`、互換ブランドが `avif` `mif1` `miaf` `MA1A` です。avifenc は PNG を 4:4:4 で符号化するので、High プロファイルの `MA1A` になります。
4:2:0 の `bbb_4k.avif` は `MA1B` です。

ブランドの組み合わせは、仕様書が「このように並べることが期待される」としているものです (順は自由)。

| 中身 | Baseline (`MA1B`) | Advanced (`MA1A`) |
|---|---|---|
| 画像の item | `avif`, `mif1`, `miaf`, `MA1B` | `avif`, `mif1`, `miaf`, `MA1A` |
| 画像シーケンス (`pict` のトラック) | `avis`, `msf1`, `miaf`, `MA1B` | `avis`, `msf1`, `miaf`, `MA1A` |
| 全サンプルが同期サンプルのシーケンス | `avis`, `avio`, `msf1`, `miaf`, `MA1B` | (仕様書に例なし) |

| プロファイル | 画像の item | 画像シーケンス |
|---|---|---|
| Baseline (`MA1B`) | AV1 Main、レベル 5.1 以下 | AV1 Main、レベル 5.1 以下 |
| Advanced (`MA1A`) | AV1 High、レベル 6.0 以下 | AV1 Main か High、どちらもレベル 5.1 以下 |

![AVIF のブランドとプロファイル](https://raw.githubusercontent.com/wiki/yoya/IO_AVIF/images/avif-brands.svg)

- すべての AVIF ファイルは MIAF に準拠し、`miaf` と、`avif` か `avis` を `ftyp` に入れます。
- 大きさやビット深度がどちらのプロファイルにも収まらない画像は、`avif` などの一般のブランドだけを名乗ります。
- ティアは制限しません。画像には時刻が無く、シーケンスでも時刻は任意だからです (仕様書の注記)。

## mdat の中は OBU の列

AV1 のデータは OBU (Open Bitstream Unit) という単位の列です。OBU は 1 バイトのヘッダと、長さ (leb128 という可変長の数) と中身でできています。
HEIF の HEVC と違い、AVIF では OBU が自分の長さを持つので、前に長さを付けずにそのまま mdat に入れます。

`alpha.avif` の mdat の始まりは次のとおりです。

```
000001a6: 0000 0059 6d64 6174 1200 0a05 180c ffd8  ...Ymdat........
000001b6: 5432 1016 4018 6100 39ab 7349 99bf 15ac  T2..@.a.9.sI....
```

| バイト | OBU |
|---|---|
| `12 00` | 種類 2 (Temporal Delimiter)、長さ 0 |
| `0a 05` + 5 バイト | 種類 1 (Sequence Header)、長さ 5 |
| `32 10` + 16 バイト | 種類 6 (Frame)、長さ 16 |

この 27 バイトが透過の画像 (item 2) で、続く 54 バイトがカラーの画像 (item 1) です。iloc の extent がそれぞれの位置 (430 と 457) を指します。

## IO_AVIF で見る

`sample/aviftree.php` は、property と item の一覧を出します ([[サンプル一覧|Samples]])。

```
% php sample/aviftree.php -f alpha.avif
Props:
[1]: ispe width:16 height:16
[2]: pixi channels:8,8,8
[3]: av1C
[4]: colr subtype:nclx
[5]: pixi channels:8
[6]: av1C
[7]: auxC auxtype:urn:mpeg:mpegB:cicp:systems:auxiliary:alpha
Items:
[1]: pitm type:av01 ref:0 offset:457 length:54
    (mdat:0x1c9,0x36) 12 00 0A 08 38 0C FF DA 40 40 81 A4 32 28 17 82 ...
    [1?]ispe:16,16 [2?]pixi:8,8,8 [3]av1C [4?]colr:nclx 
[2]: auxl:1 type:av01 ref:0 offset:430 length:27
    (mdat:0x1ae,0x1b) 12 00 0A 05 18 0C FF D8 54 32 10 16 40 18 61 00 ...
    [1?]ispe:16,16 [5?]pixi:8 [6]av1C [7?]auxC 
Warning:
```

av1C の中身は `sample/avifdump.php` で見ます。

```
% php sample/avifdump.php -f alpha.avif
(略)
|-|-|-      type:av1C(offset:279 len:12):
              marker:1 version:1 seq_profile:1 seq_level_idx_0:0
              seq_tier_0:0 high_bitdepth:0 twelve_bit:0 monochrome:0
              chroma_subsampling_x:0 chroma_subsampling_y:0
              chroma_sample_position:0 initial_presentation_delay_present:0
              configOBUs:
(略)
|-|-|-      type:av1C(offset:324 len:12):
              marker:1 version:1 seq_profile:0 seq_level_idx_0:0
              seq_tier_0:0 high_bitdepth:0 twelve_bit:0 monochrome:1
              chroma_subsampling_x:1 chroma_subsampling_y:1
              chroma_sample_position:0 initial_presentation_delay_present:0
              configOBUs:
(略)
```

1 つ目がカラーの画像 (4:4:4)、2 つ目が透過の画像 (白黒) の設定です。

# レベル 3: 詳細

## av1C

av1C は AV1 の設定 (AV1CodecConfigurationRecord) で、FullBox ではありません。先頭の 4 バイトにビットを詰め、その後に configOBUs が続きます。

![av1C のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_AVIF/images/avif-av1c.svg)

| ビット | 内容 | IO_ISOBMFF のキー |
|---|---|---|
| 1 | marker (1) | `marker` |
| 7 | version (1) | `version` |
| 3 | seq_profile (0: Main、1: High、2: Professional) | `seq_profile` |
| 5 | seq_level_idx_0 (レベル。13 は 5.1) | `seq_level_idx_0` |
| 1 | seq_tier_0 | `seq_tier_0` |
| 1 | high_bitdepth (10 ビット以上) | `high_bitdepth` |
| 1 | twelve_bit (12 ビット) | `twelve_bit` |
| 1 | monochrome | `monochrome` |
| 1, 1 | chroma_subsampling_x, chroma_subsampling_y (両方 1 なら 4:2:0、両方 0 なら 4:4:4) | `chroma_subsampling_x`, `chroma_subsampling_y` |
| 2 | chroma_sample_position | `chroma_sample_position` |
| 3 | reserved (0) | (読み捨てる) |
| 1 | initial_presentation_delay_present | `initial_presentation_delay_present` |
| 4 | initial_presentation_delay_minus_one (present が 1 のとき) か reserved | `initial_presentation_delay_minus_one` |
| 残り | configOBUs: Sequence Header OBU などの OBU の列 (無くてもよい) | `configOBUs` |

`bbb_4k.avif` の av1C は次のとおりです。

```
000000f6: 0000 001a 6176 3143 810d 0c00 0a0c 0000  ....av1C........
00000106: 006a efbf e1bd fff9 8040                 .j.......@
```

`81` (marker 1、version 1)、`0d` (Main、レベル 5.1)、`0c` (4:2:0)、`00` の後に、configOBUs として 14 バイトの Sequence Header OBU (`0a 0c` + 12 バイト) が続きます。
avifenc で作った `alpha.avif` の av1C は 4 バイトだけで、configOBUs がありません。

## OBU のヘッダ

![OBU のヘッダのビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_AVIF/images/avif-obu.svg)

| ビット | 内容 |
|---|---|
| 1 | obu_forbidden_bit (0) |
| 4 | obu_type (下の表) |
| 1 | obu_extension_flag (1 なら、次の 1 バイトに temporal_id と spatial_id) |
| 1 | obu_has_size_field (1 なら、ヘッダの後に leb128 の長さ) |
| 1 | obu_reserved_1bit |

| obu_type | 名前 |
|---|---|
| 0 | (予約) |
| 1 | OBU_SEQUENCE_HEADER (大きさ、プロファイル、色など) |
| 2 | OBU_TEMPORAL_DELIMITER (時刻の区切り) |
| 3 | OBU_FRAME_HEADER |
| 4 | OBU_TILE_GROUP |
| 5 | OBU_METADATA (HDR の情報など) |
| 6 | OBU_FRAME (フレームヘッダとタイルグループを合わせたもの) |
| 7 | OBU_REDUNDANT_FRAME_HEADER |
| 8 | OBU_TILE_LIST (AV1-ISOBMFF ではサンプルに入れてはいけない) |
| 9〜14 | (予約) |
| 15 | OBU_PADDING |

各種類の中身、メタデータの種類、特別な値は [IO_AV1 の AV1 形式](https://github.com/yoya/IO_AV1/wiki/Format) のレベル 3 にあります。

leb128 は、各バイトの下位 7 ビットを、下の桁から順に並べた数です (最上位ビットが 1 なら次のバイトに続く)。
`tiny.avif` ([ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) の例) の Frame の長さ `e5 01` は、0x65 + (0x01 << 7) = 229 です。

AV1 の画像の item のデータは、同期 (キーフレーム) のサンプルと同じ形で、Sequence Header OBU をちょうど 1 つ含みます。

## 透過と深度

透過は、白黒で符号化した別の item にします。

| 項目 | 値 |
|---|---|
| item の種類 | `av01` |
| auxC の aux_type | `urn:mpeg:mpegB:cicp:systems:auxiliary:alpha` (深度なら `...:auxiliary:depth`) |
| iref | `auxl` (透過の item → カラーの item) |
| colr | 透過の item には付けない (付いていても読む側は無視する) |

`alpha.avif` の iref は次のとおりで、item 2 から item 1 への `auxl` です。

```
000000c9: 0000 001a 6972 6566 0000 0000 0000 000e  ....iref........
000000d9: 6175 786c 0002 0001 0001                 auxl......
```

## AVIF で使う box と property の一覧

AVIF v1.2.0 は、画像の item を持つファイルの box を 2 つの表にしています。1 つ目は必ず要る box、2 つ目はあってもよい box です。版 (version) の列にある以外の版は使えません (essential でない property は例外)。`free` と `skip` はどの階層にあってもよく、読む側は無視します。表に無い box が `meta` の下にあってもよく、読む側は無視してかまいません。

![AVIF の box の木](https://raw.githubusercontent.com/wiki/yoya/IO_AVIF/images/avif-box-tree.svg)

必ず要る box です。

| box | 親 | 版 | 中身 | IO_ISOBMFF |
|---|---|---|---|---|
| `ftyp` | (最上位) | - | ブランド。ファイルの先頭に置く | 解釈する |
| `meta` | (最上位) | 0 | item の情報の入れ物 | 解釈する |
| `hdlr` | `meta` | 0 | ハンドラ `pict` | 解釈する |
| `pitm` | `meta` | 0, 1 | 主画像の item_ID | 解釈する |
| `iloc` | `meta` | 0, 1, 2 | item のデータの位置 | 解釈する |
| `iinf` | `meta` | 0, 1 | `infe` の一覧 | 解釈する |
| `infe` | `iinf` | 2, 3 | item の番号と種類 (`av01` など) | 解釈する |
| `iprp` | `meta` | - | property の入れ物 | 解釈する |
| `ipco` | `iprp` | - | property の並び。ipma はここでの 1 始まりの番号で指す | 解釈する |
| `av1C` | `ipco` | - | AV1 の設定 (レベル 3 の「av1C」) | 解釈する |
| `ispe` | `ipco` | 0 | 幅と高さ | 解釈する |
| `pixi` | `ipco` | 0 | チャンネルの数と各ビット深度 | 解釈する |
| `ipma` | `iprp` | 0, 1 | item と property の対応と essential のビット | 解釈する |
| `mdat` | (最上位) | - | 符号化したデータ。データを `idat` に置くなら要らない | 中身は解釈しない |

あってもよい box です。

| box | 親 | 版 | 中身 | IO_ISOBMFF |
|---|---|---|---|---|
| `dinf`, `dref` | `meta` | -, 0 | データの所在 (同じファイルか) | 解釈する |
| `iref` | `meta` | 0, 1 | item の間の向きのある参照。版 1 は item_ID が 32 ビット | 解釈する |
| `auxl` | `iref` | - | 補助画像 → 主画像 | 解釈する |
| `thmb` | `iref` | - | サムネイル → 主画像 | 解釈する |
| `dimg` | `iref` | - | 派生画像 → 材料の画像 | 解釈する |
| `prem` | `iref` | - | 色の値がアルファで乗算済み (premultiplied) であることを示す | 生のまま |
| `cdsc` | `iref` | - | メタデータ (Exif など) → 画像 | 解釈する |
| `idat` | `meta` | - | 小さなデータ (グリッドの定義など) | 生のまま (aviftree.php はグリッドの定義を表示する) |
| `grpl` | `meta` | - | エンティティグループの入れ物 | 生のまま |
| `altr` | `grpl` | 0 | 代わりになるもの同士のグループ。1 つだけ表示する | 生のまま |
| `ster` | `grpl` | 0 | ステレオ画像の組 | 生のまま |
| `pasp` | `ipco` | - | 画素の縦横比。AVIF では 1:1 だけ | 解釈する |
| `colr` | `ipco` | - | 色の情報 (`nclx` か ICC) | 解釈する |
| `auxC` | `ipco` | 0 | 補助画像の種類の URN | 解釈する |
| `clap` | `ipco` | - | 切り取り | 解釈する |
| `irot` | `ipco` | - | 90 度単位の回転 | 解釈する |
| `imir` | `ipco` | - | 鏡像反転 | 生のまま |
| `clli` | `ipco` | - | HDR のコンテンツの明るさ (MaxCLL、MaxFALL) | 生のまま |
| `cclv` | `ipco` | - | HDR のコンテンツの色の範囲 | 生のまま |
| `mdcv` | `ipco` | - | HDR のマスタリングディスプレイの色の範囲 | 生のまま |
| `amve` | `ipco` | - | 想定する視聴環境の明るさ | 生のまま |
| `reve` | `ipco` | 0 | マスタリングしたときの視聴環境 | 生のまま |
| `ndwt` | `ipco` | 0 | 基準の拡散白の明るさ | 生のまま |
| `a1op` | `ipco` | - | 処理する操作点の番号 (AVIF) | 生のまま |
| `lsel` | `ipco` | - | 表示するレイヤ (HEIF) | 生のまま |
| `a1lx` | `ipco` | - | レイヤごとのバイト数 (AVIF) | 生のまま |
| `cmin` | `ipco` | 0 | カメラの内部パラメータ | 生のまま |
| `cmex` | `ipco` | 0 | カメラの外部パラメータ | 生のまま |

「生のまま」は、IO_ISOBMFF がその box を中身を読まずにバイト列として持ち、build でそのまま書き戻すことを表します。

## item の種類

| item_type | 名前 | データ | IO_ISOBMFF |
|---|---|---|---|
| `av01` | AV1 Image Item | 同期サンプルと同じ OBU の列。シーケンスヘッダをちょうど 1 つ含む。`av1C` を必ず関連付ける | iloc で位置を出す。OBU は解釈しない |
| `grid` | グリッド派生画像 (HEIF) | `dimg` で指した画像をタイル状に並べる。定義は多くは `idat` | 定義が `idat` にあれば、aviftree.php が行数・列数と出力の大きさを出す |
| `tmap` | トーンマップ派生画像 (HEIF) | 基本画像とゲインマップから、明るさの範囲の違う画像を作る。基本画像と `altr` でまとめ、ゲインマップは隠し item にすることが勧められている | 生のまま |
| `sato` | Sample Transform 派生画像 (AVIF v1.2.0) | 複数の入力画像の同じ位置の値を整数の式で組み合わせる (下の表) | 生のまま |

補助画像 (アルファと深度) は、item の種類は `av01` のままで、`auxC` と `auxl` で区別します。

## 補助画像の決まり

| 決まり | 出典の版 |
|---|---|
| 補助画像のシーケンスヘッダは `mono_chrome` 1 | v1.0.0 から |
| 補助画像のシーケンスヘッダは `color_range` 1 (フルレンジ) | v1.1.0 で追加 |
| アルファの画像は、主画像と同じビット深度で符号化する | v1.1.0 で追加 |
| アルファの画像の `colr` は付けない方がよく、付いていても読む側は無視する | v1.1.0 で追加 |
| 深度の画像の aux_type は `urn:mpeg:mpegB:cicp:systems:auxiliary:depth` | v1.0.0 から |

AV1 は 3 成分か 1 成分 (白黒) の画像しか符号化できないので、それ以外の成分は補助画像を増やして持たせます。item の数の上限 (item_ID は 16 ビットか 32 ビット) が成分の数の上限になる、と仕様書の注記にあります。

## 層を持つ画像 (a1op、lsel、a1lx)

AV1 の空間レイヤを使うと、1 つの item のデータに解像度や画質の違う複数のフレームを入れられます。どれを処理し、どれを表示するかを、次の 3 つの property で決めます。

| property | 構文 | 意味 | essential |
|---|---|---|---|
| `a1op` | `op_index` u(8) | 処理する操作点の番号 (0〜`operating_points_cnt_minus_1`)。無ければ読む側が選んでよい | 付けるなら必ず essential |
| `lsel` | `layer_id` u(16) | 表示する `spatial_id` (0〜3)。0xFFFF は「最上位のレイヤだけ、または途中のレイヤも順に表示してよい」(プログレッシブ表示) | (HEIF の決まり) |
| `a1lx` | 予約 7 ビット、`large_size` 1 ビット、`layer_size[3]` (各 16 ビット、`large_size` が 1 なら 32 ビット) | 最後を除く各レイヤのバイト数。0 は「ここで終わり」で、以降も 0 | essential にしない |

- レイヤが 1 つだけの item には `a1lx` を付けない方がよく、操作点が 1 つだけなら `a1op` も付けない方がよいとされています。
- 最後のレイヤの大きさは、item の大きさから `layer_size` の合計を引いて求めます。`[X, 0, 0]` は 2 レイヤ、`[X, Y, 0]` は 3 レイヤです。配列の位置は `spatial_id` と同じとは限りません。
- `ispe` は、`lsel` が無いか 0xFFFF のときは選んだ操作点 (無ければ 0) で最後に復号されるフレームの大きさ、`lsel` がそれ以外ならそのレイヤの出力の大きさです。v1.2.0 からは、AV1 の `UpscaledWidth` と `FrameHeight` に合わせます (スーパーレゾリューションの拡大後の幅)。

tests/data の `alpha.avif` の `a1lx` と `a1op` です (値は make.php が入れた試験用のもの)。

```
000001a8: 0000 000f 6131 6c78 0000 0100 0200 0300  ....a1lx........
000001b8: 0000 0961 316f 7000 ...                  ...a1op.
```

`a1lx` は `00` (`large_size` 0) の後に 16 ビットの `00 01`、`00 02`、`00 03`、`a1op` は `op_index` 0 です。ipma では `a1op` (8 番) が `88` で essential、`a1lx` (7 番) が `07` で essential でない形になっています。

```
000001cc: 0000 0020 6970 6d61 0000 0000 0000 0002  ... ipma........
000001dc: 0001 0601 8203 0788 0900 0204 0184 0586  ................
```

item 1 は 6 個 (`01 82 03 07 88 09`)、item 2 は 4 個 (`01 84 05 86`) の対応を持ちます。各バイトの最上位ビットが essential、下位 7 ビットが ipco の中の番号です。

## Sample Transform (sato) のトークン

`sato` の item のデータは、逆ポーランド記法の式です。先頭の 1 バイトが版 (2 ビット、0)、予約 (4 ビット)、`bit_depth` (2 ビット) で、続く `token_count` (8 ビット) 個のトークンをスタックで評価します。`bit_depth` は途中の計算の精度で、0 = 8 ビット、1 = 16、2 = 32、3 = 64 の符号付き整数です。

| `token` | 名前 | 種類 | スタックに積む値 |
|---|---|---|---|
| 0 | constant | 被演算子 | 続く 2^(bit_depth+3) ビットの符号付き定数 |
| 1〜32 | sample | 被演算子 | token 番目 (1 始まり) の入力画像の、同じ位置・同じチャンネルの値 |
| 33〜63 | (予約) | | |
| 64 | negation | 単項 | −L |
| 65 | absolute value | 単項 | \|L\| |
| 66 | not | 単項 | ビット反転 |
| 67 | bsr | 単項 | L > 0 なら最上位の 1 のビット位置 (0 始まり)、それ以外は 0 |
| 68〜127 | (予約) | | |
| 128 | sum | 二項 | L + R |
| 129 | difference | 二項 | L − R |
| 130 | product | 二項 | L × R |
| 131 | quotient | 二項 | R が 0 なら L、それ以外は 0 方向に切り捨てた L ÷ R |
| 132 | and | 二項 | ビット積 |
| 133 | or | 二項 | ビット和 |
| 134 | xor | 二項 | 排他的論理和 |
| 135 | pow | 二項 | L が 0 なら 0、それ以外は切り捨てた L^R |
| 136 | min | 二項 | 小さい方 |
| 137 | max | 二項 | 大きい方 |
| 138〜255 | (予約) | | |

- 二項演算子は、先に右の被演算子 R、次に左の L をスタックから取り出します。
- 途中の結果が精度を超えたら、−2^(num_bits−1) か 2^(num_bits−1) − 1 に置き換えます (飽和)。読む側はこの検査をしなければなりません。0 での割り算も上のとおりエラーにしません。
- 版が 0 でないもの、予約のトークンを含むものは、読む側が item ごと無視します。
- 入力画像には、色空間の変換も伝達特性もかけません。出力は `pixi` のビット深度と `nclx` の `full_range_flag` の範囲に収めます。
- 8〜12 ビットの AV1 の画像に上位ビットを入れ、残りの下位ビットを別の画像にすると、16 ビット以上の精度を持たせつつ、`sato` を知らない読み手には通常の画像を見せられます (仕様書の付録 A の例)。

![sato のトークンの値の割り当てと評価の例](https://raw.githubusercontent.com/wiki/yoya/IO_AVIF/images/avif-sato.svg)

## 特別な意味を持つ値と決まり

| 対象 | 値 | 意味 |
|---|---|---|
| `av1C` の 1 バイト目の最上位ビット (`marker`) | 1 | OBU ヘッダの `obu_forbidden_bit` (0) と取り違えないための印。`version` と合わせて 1 バイト目は常に `81` |
| `av1C` の `twelve_bit` | シーケンスヘッダに無いとき | 0 |
| `av1C` の色差のフィールド | シーケンスヘッダで決まらないとき | `chroma_subsampling_x`、`_y`、`chroma_sample_position` は 0 |
| `av1C` の configOBUs | シーケンスヘッダ | AVIF では入れない方がよい (SHOULD NOT)。入れるなら item のデータのものと同じにする |
| `av1C` の各フィールド | | item のデータのシーケンスヘッダと一致させる。`pixi` があればビット深度とチャンネル数も合わせる |
| `lsel` の `layer_id` | 0xFFFF | 表示するレイヤを決めない (プログレッシブ表示を許す) |
| `a1lx` の `layer_size` | 0 | ここで終わり。以降も 0 |
| `sato` の途中の結果 | 精度の外 | 最小値か最大値に置き換える |
| `pasp` | 1:1 以外 | AVIF では使えない |
| `clap` | 原点 | 切り取る前の画像を別の隠していない item として持たない限り、左上 (0, 0) に固定 |
| `grid` の材料の画像 | 変形の property | `clap`、`irot`、`imir` などはグリッドの item にだけ付ける。材料の画像には付けない |
| `free`、`skip` | どこでも | 読む側は無視する |

`alpha.avif` (tests/data) の 2 つの `av1C` は、上の決まりを 4 バイトで見る例です。

```
00000124: 0018 6176 3143 8101 0c00 0a0b ...        ..av1C......
0000014a: 0000 0018 6176 3143 8101 5c13 0a0b ...  ....av1C..\...
```

| バイト | 1 つ目 (カラー) | 2 つ目 (アルファ) |
|---|---|---|
| 1 | `81`: marker 1、version 1 | `81` |
| 2 | `01`: seq_profile 0、seq_level_idx_0 1 (2.1) | `01` |
| 3 | `0c`: 0000 1100 = tier 0、8 ビット、カラー、4:2:0、位置 0 | `5c`: 0101 1100 = high_bitdepth 1 (10 ビット)、monochrome 1、4:2:0 |
| 4 | `00`: 初期表示遅延なし | `13`: 0001 0011 = 予約 000、present 1、`initial_presentation_delay_minus_one` 3 |

続く `0a 0b ...` は configOBUs で、make.php が入れたダミーのシーケンスヘッダ OBU です (中身は AV1 として正しくありません)。

# レベル 4: 実務

## 表示までの手順

1. ftyp に `avif` があるか確かめます。
2. pitm の item を探し、種類が `av01` なら iloc でデータを取り出します。`grid` なら材料の item を集めます ([HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) の「グリッド」)。
3. データ (OBU の列) を AV1 の復号器に渡します。configOBUs の Sequence Header は、データの中にもあるので、ふつうは前に付けなくても復号できます。
4. `auxl` で主画像を指し、auxC が alpha の item があれば、それも復号して透過にします。
5. ipma の順に clap、irot、imir を適用し、colr (nclx か ICC) で色を合わせます。

## プロファイルと版の違い

- AV1 の seq_profile が 0 (Main) なら 4:2:0 と白黒、1 (High) なら 4:4:4 も使えます。10 ビットや 12 ビットは high_bitdepth と twelve_bit で表します。
- 画像シーケンス (`avis`) は moov の track を持ち、アニメーションに使います。IO_AVIF はその track の中 (stbl) を解釈しません。

## よくある落とし穴・互換性

- Temporal Delimiter: AV1 の ISOBMFF の仕様は、サンプルに Temporal Delimiter を入れないよう勧めていますが、avifenc (libavif 1.4.2) は item のデータの先頭に入れます (上の `12 00`)。読む側はどちらでも読めるようにします。
- configOBUs が空の av1C: avifenc は configOBUs を書きません。Sequence Header は item のデータから読みます。
- 表示の大きさ: clap があるときは、ispe ではなく切り取った後の大きさが表示の大きさです。
- 透過の画像の色: 透過の item に colr が付いていても無視します。
- MA1B と MA1A: 4:4:4 にすると High プロファイルになり、Baseline (`MA1B`) を名乗れません。

## 安全 (攻撃に使われる点)

- OBU の長さ: leb128 の長さが item のデータの外を指すことがあります。長さは 8 バイトまでで打ち切り、残りのバイト数と比べます。
- 大きさ: Sequence Header の幅と高さ、グリッドの出力の大きさで、大量のメモリを取らせられます。
- 共通の注意は [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format) と [HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) の「安全」にあります。

## 仕様の版

| 版 | 日付 | 主な変更 |
|---|---|---|
| v1.0.0 | 2019-02-19 | 最初の版。`avif` `avis` `avio`、`MA1B` `MA1A`、`av1C`、アルファと深度 |
| v1.1.0 | 2022-04-15 | 層を持つ画像の property (`a1op`、`a1lx`、`lsel` の使い方)。補助画像をフルレンジに、アルファの `colr` を無視、アルファと主画像のビット深度をそろえる。`ContentColourVolumeBox` (`cclv`)。`image/avif-sequence` という MIME タイプの定義をやめた |
| v1.2.0 | 2025-10-16 | 必要な box の表。`ispe` の幅を `UpscaledWidth` に。`av1C`、メタデータ OBU、property の関係を明確化。`tmap`、`grpl`、`altr`。Sample Transform (`sato`) と付録 A。`clap` の制限 |

日付は仕様書のソース (GitHub の AOMediaCodec/av1-avif のタグ) の `Date:` の値です。

## 脆弱性の例

| CVE | 実装 | 内容 |
|---|---|---|
| CVE-2025-48174 | libavif 1.3.0 より前 | `stream.c` の `makeRoom` で `stream->offset + size` が整数オーバーフローし、バッファオーバーフローになる |
| CVE-2023-6704 | Google Chrome 120.0.6099.109 より前の libavif | 細工した画像ファイルによる解放後使用 (use after free) |

AV1 の復号器側の脆弱性は [IO_AV1 の AV1 形式](https://github.com/yoya/IO_AV1/wiki/Format) にあります。

## 道具

| 道具 | 使い方 |
|---|---|
| `php sample/aviftree.php -f file.avif` | property と item の一覧 |
| `php sample/avifdump.php -f file.avif` | box の木と av1C の中身 |
| `avifenc in.png out.avif` | PNG などから AVIF を作る (libavif) |
| `avifdec --info file.avif` | 大きさ、ビット深度、4:2:0 などの形、透過、色の番号を出す |
| `heif-info file.avif` | libheif で item、透過、サムネイルを出す |
| `xxd file.avif` | バイト列をそのまま見る |

## IO_AVIF でどこまで読めるか

box と property の解釈はすべて IO_ISOBMFF が行います。av1C は先頭の 4 バイトを解釈し、configOBUs はバイト列のまま持ちます。
a1op, a1lx, lsel, clli, mdcv と、mdat の中の OBU は解釈しません。`tree()` は av1C の中身を出しません。
細かい制限は [[設計|Design]] の「既知の制限」と、[IO_ISOBMFF の既知の制限](https://github.com/yoya/IO_ISOBMFF/wiki/Design#既知の制限) にあります。

## アルファの所在は auxl と iloc の二段引き

tests/data の `alpha.avif` (make.php で作る 514 バイトの生成データ。上の例の avifenc で作った `alpha.avif` とは別のファイル) では、item 1 がカラー、item 2 がアルファです。`auxl` の向きは 2 → 1 で、補助画像から主画像を指します。カラーの item の property だけをたどっても、アルファのバイト列には届きません。

このファイルでは、item 2 の base_offset をカラーのデータの直後に置き、extent を相対位置 0・長さ 2 と、相対位置 2・長さ 3 の 2 つに分けています。順につなぐと `AL` + `PHA` で、配置を確かめるための文字列です。`auxC` が補助画像の用途を、`iloc` がデータの位置を受け持つので、片方だけでは対応を復元できません。

```mermaid
flowchart TD
A["item 2"] -->|auxl| B["item 1 カラー"]
A -->|auxC| C["用途はアルファ"]
A -->|iloc| D["extent 0 の AL"]
A -->|iloc| E["extent 1 の PHA"]
D --> F["ALPHA"]
E --> F
```

[テストデータ生成コード](https://github.com/yoya/IO_AVIF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_AVIF/blob/master/tests/run.php)

## うんちく

- AVIF の FourCC は大文字小文字で役割が分かれています。item の種類とサンプルエントリは小文字の `av01`、AV1-ISOBMFF のファイルのブランドも `av01` で、IVF の FourCC は大文字の `AV01` です。
- Baseline のレベルを 5.1 にしたのは、1 枚の符号化画像が 4K を超えないようにするためです。レベル 5.1 の制限では、画素数 8912896、幅 8192、高さ 4352 までです。それより大きい画像は `grid` で組み立てます (仕様書の注記)。
- 仕様書の編集者には Google と Apple の名前が並び、以前の編集者には Netflix と Microsoft の名前があります (v1.2.0 の仕様書の表紙)。
- v1.1.0 は、画像シーケンス用の MIME タイプ `image/avif-sequence` の定義を取りやめました。シーケンスでも `image/avif` を使います。
- v1.2.0 の `sato` は、AV1 の 12 ビットまでという制限を、コンテナの側の整数演算で越えるための仕組みです。

## 仕様

- [AV1 Image File Format (AVIF)](https://aomediacodec.github.io/av1-avif/) (AOMedia)
- [AV1 Codec ISO Media File Format Binding](https://aomediacodec.github.io/av1-isobmff/) (av1C と、ISOBMFF に AV1 を入れる決まり)
- [AV1 Bitstream & Decoding Process Specification](https://aomediacodec.github.io/av1-spec/) (OBU の形)
- ISO/IEC 23008-12 (HEIF)、ISO/IEC 23000-22 (MIAF) (有償)
- [libavif](https://github.com/AOMediaCodec/libavif) (AVIF の読み書きの実装)
- [AV1 Image File Format v1.2.0 のソース](https://github.com/AOMediaCodec/av1-avif) (GitHub。タグ `v1.0.0`、`v1.1.0`、`v1.2.0`。box の表、層を持つ画像、sato、変更履歴)
- [AV1 Codec ISO Media File Format Binding v1.3.0](https://aomediacodec.github.io/av1-isobmff/v1.3.0.html) (av1C の marker と各フィールドの決まり)
- [CVE-2025-48174](https://www.cve.org/CVERecord?id=CVE-2025-48174) (libavif)、[CVE-2023-6704](https://www.cve.org/CVERecord?id=CVE-2023-6704) (Chrome の libavif)
