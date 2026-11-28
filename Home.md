# 紹介

IO_AVIF は、AVIF (AV1 Image File Format) のバイナリを解釈・編集する PHP ライブラリです。
`IO_AVIF` は [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF) の `IO_ISOBMFF` をそのまま継承したクラスで、box の解釈・書き出し・ダンプは IO_ISOBMFF が行います ([IO_ISOBMFF の Wiki](https://github.com/yoya/IO_ISOBMFF/wiki))。
av1C などの AVIF の box も IO_ISOBMFF が扱います。このパッケージには、AVIF 向けのサンプルツールとサンプル画像 `avif-samples/bbb_4k.avif` が入っています。

ライセンスは MIT です。`avif-samples/bbb_4k.avif` の著作権表示は `avif-samples/copyright.md` にあります (Creative Commons Attribution 3.0)。

# 概要

## インストール

```
% composer require yoya/io_avif
```

PHP 5.4 以降と、IO_Bit (`~2.4.0 || ^4.0`)、IO_ISOBMFF (`~2.0 || ^4.0`) が必要です。IO_ISOBMFF を通して [IO_ICC](https://github.com/yoya/IO_ICC) も使います。
composer を使わないときは、それぞれを clone して include_path に並べます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_ICC.git
% git clone https://github.com/yoya/IO_ISOBMFF.git
% git clone https://github.com/yoya/IO_AVIF.git
% php -d include_path=.:IO_Bit:IO_ICC:IO_ISOBMFF:IO_AVIF IO_AVIF/sample/aviftree.php -f IO_AVIF/avif-samples/bbb_4k.avif
```

## できること

すべて IO_ISOBMFF の機能です。

- box の木のダンプ (av1C の中身も出す)
- property と item の一覧
- box の削除、ICC プロファイルの追加、書き出し (mdat が動いた分、iloc のオフセットを書き直す)

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_AVIF/wiki/Design) | IO_ISOBMFF との継承関係、av1C の扱い、既知の制限 |
| [利用方](https://github.com/yoya/IO_AVIF/wiki/Usage) | av1C を読む、item を探す、編集して書き出すコード例 |
| [サンプル一覧](https://github.com/yoya/IO_AVIF/wiki/Samples) | `sample/` のスクリプトの使い方と出力例 |
| [AVIF 形式](https://github.com/yoya/IO_AVIF/wiki/Format) | AVIF の構造の解説 (入門から実務まで、図付き) |

メソッドの一覧は [IO_ISOBMFF の機能](https://github.com/yoya/IO_ISOBMFF/wiki/API) にあります (IO_AVIF が足したメソッドは無い)。

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki) | box の解釈を IO_ISOBMFF から継承する (依存) |
| [IO_AV1](https://github.com/yoya/IO_AV1/wiki) | 画像データの AV1 の形式 |
| [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki) | 同じ HEIF の仕組み (item と property) で HEVC を使う画像形式 |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki), [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki), [IO_WebP](https://github.com/yoya/IO_WebP/wiki), [IO_Exif](https://github.com/yoya/IO_Exif/wiki), [IO_ICC](https://github.com/yoya/IO_ICC/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php tests/run.php
```

IO_ISOBMFF・IO_Bit・IO_ICC は vendor/ (composer install) か include_path から読みます (例: `php -d include_path=.:../IO_Bit:../IO_ICC:../IO_ISOBMFF tests/run.php`)。
失敗すると終了コード 1 を返します。
