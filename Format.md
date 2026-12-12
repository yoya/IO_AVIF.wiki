[[Home]] > [[AVIF 形式|Format]]

# AVIF 形式

AVIF の画像ファイルがどう組み立てられているかを、段階を追って説明します。
AVIF は HEIF の仕組みに AV1 の画像を入れたものです。box の作りと item の仕組みは [ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format)、property (ipco / ipma) や補助画像、グリッドは [HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format) にあります。
このページは、AVIF に固有の部分 (ブランド、av1C、mdat の中の AV1 のデータ、透過) を扱います。
IO_AVIF での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | AVIF の画像を使ったことがある人 | AVIF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ブランド、実際のバイト列、mdat の中の OBU、ダンプ |
| 3. 詳細 | パーサを書く・直す人 | av1C のビット配置、OBU のヘッダ、透過、AVIF の property |
| 4. 実務 | 実際のファイルを扱う人 | 表示までの手順、プロファイルの違い、落とし穴、安全、道具 |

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
| 1 | OBU_SEQUENCE_HEADER (大きさ、プロファイル、色など) |
| 2 | OBU_TEMPORAL_DELIMITER (時刻の区切り) |
| 3 | OBU_FRAME_HEADER |
| 4 | OBU_TILE_GROUP |
| 5 | OBU_METADATA (HDR の情報など) |
| 6 | OBU_FRAME (フレームヘッダとタイルグループを合わせたもの) |
| 7 | OBU_REDUNDANT_FRAME_HEADER |
| 8 | OBU_TILE_LIST |
| 15 | OBU_PADDING |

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

## AVIF で使う property

| type | 内容 | IO_ISOBMFF |
|---|---|---|
| `av1C` | AV1 の設定。`av01` の item には必ず付け、essential にすることが勧められている | 解釈する |
| `ispe` `pixi` `colr` `auxC` `irot` `clap` | HEIF と共通 ([HEIF 形式](https://github.com/yoya/IO_HEIF/wiki/Format)) | 解釈する |
| `a1op` | Operating Point Selector: 層を持つ画像で、どの operating point を使うか (8 ビットの op_index)。付けるなら essential | 解釈しない |
| `a1lx` | Layered Image Indexing: 層ごとのデータの大きさ。essential にしない | 解釈しない |
| `lsel` | Layer Selector (HEIF の property): 表示する層 | 解釈しない |
| `clli` `mdcv` | HDR の明るさの情報、マスタリングディスプレイの色域 | 解釈しない |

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

## 仕様

- [AV1 Image File Format (AVIF)](https://aomediacodec.github.io/av1-avif/) (AOMedia)
- [AV1 Codec ISO Media File Format Binding](https://aomediacodec.github.io/av1-isobmff/) (av1C と、ISOBMFF に AV1 を入れる決まり)
- [AV1 Bitstream & Decoding Process Specification](https://aomediacodec.github.io/av1-spec/) (OBU の形)
- ISO/IEC 23008-12 (HEIF)、ISO/IEC 23000-22 (MIAF) (有償)
- [libavif](https://github.com/AOMediaCodec/libavif) (AVIF の読み書きの実装)
