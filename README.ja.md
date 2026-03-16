Japanese markdown chunk:
# shinonome-font
The English README is available here: [README.md](README.md)

しののめフォントファミリーは、12、14、16、および18ドットサイズの高品質で読みやすいビットマップフォントのセットで、Latin1、JIS X 0201、およびJIS X 0208のフォントが含まれています。

## 機能

- Latin1、JIS X 0201、JIS X 0208の12、14、16、18ドットフォント
- ゴシック、明朝、丸文字(円形)スタイルを含む
- 太字と斜体のバリアントをサポート

## 要件

- GNU awk 3.0.4 以降
- Perl 5.00503 以降

## 使用方法

### インストール

1. `./configure --with-fontdir=/usr/X11R6/lib/X11/fonts/japanese` を実行する
2. `make` を実行する
3. `make install` を実行する

オプションとして、`fonts.alias` ファイルをインストールするには:

1. `make install-alias` を実行する

### カスタマイズ

1. `make src` を実行して、各サブディレクトリの元ファイルを生成する
2. `font_src.bit` または `font_src_diff.bit` ファイルを必要に応じて変更する
3. `make renew` と `make distclean` を実行してソースをクリーンアップする

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
