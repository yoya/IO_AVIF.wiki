[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_AVIF` | `IO_ISOBMFF` を継承しただけのクラス (追加のメソッドもプロパティも無い) |
| `IO_ISOBMFF` (別パッケージ) | box の木の parse / build / dump / tree、iloc のオフセットの書き直し |
| `IO_Bit`, `IO_ICC` (別パッケージ) | ビット単位の読み書き / ICC プロファイルの表示 |

## IO_ISOBMFF との関係

```
IO_ISOBMFF          box の parse / build / dump / tree、iloc の書き直し
 ├─ IO_HEIF         fromHEVC(), toHEVC(), getHEVCBuildInfo() を足す
 └─ IO_AVIF         何も足さない
```

- `new IO_ISOBMFF()` を `new IO_AVIF()` に替えても、動きは同じです。box の配列のキー、`propTree` / `itemTree` の形、オプション、build の流れは [IO_ISOBMFF の設計](https://github.com/yoya/IO_ISOBMFF/wiki/Design) を見てください。
- `sample/` の avif*.php は、IO_ISOBMFF の `isobmff*.php` のクラス名を `IO_AVIF` に替えたものです (avifdump.php はオプションの扱いの書き方が違うだけ)。
- HEVC を扱う [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki/Design) と違い、AV1 のビットストリームとの変換はありません。

## AVIF の box

AVIF のファイルでよく使う box と、IO_ISOBMFF での扱いです。

| box | 扱い |
|---|---|
| ftyp | `major` が `avif`、`alt` に `mif1`, `avif`, `miaf` など |
| infe | `itemType` が `av01` (画像)、`Exif` など |
| av1C | 解釈して作り直す。キーは `marker`, `version`, `seq_profile`, `seq_level_idx_0`, `seq_tier_0`, `high_bitdepth`, `twelve_bit`, `monochrome`, `chroma_subsampling_x`, `chroma_subsampling_y`, `chroma_sample_position`, `initial_presentation_delay_present`, `initial_presentation_delay_minus_one`, `configOBUs` (残りのバイト列) |
| ispe, colr, pixi, irot, clap, auxC | IO_ISOBMFF の共通の property として解釈する |
| a1op, a1lx, lsel, clli, mdcv など | 解釈しない (build では元のバイト列を写す) |
| mdat | AV1 の OBU の列。中身は解釈しない |

# 既知の制限

- IO_ISOBMFF の制限をそのまま受け継ぐ ([IO_ISOBMFF の既知の制限](https://github.com/yoya/IO_ISOBMFF/wiki/Design#既知の制限))。
- `tree()` は av1C の中身 (プロファイル、ビット深度など) を出さない。aviftree.php に `-v` を付けると、`tree()` の後に各 av1C のプロファイル、レベル、ティア、ビット深度、モノクロのフラグを出現順に出す。ほかの値は avifdump.php で見る。
- a1op, a1lx, lsel, clli, mdcv などの AVIF 向けの property は解釈しない。ダンプにはキーが出ず、値を変えて書き出すこともできない。
- AV1 のビットストリーム (OBU) は解釈しない。
