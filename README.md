# shinonome-font
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

The Shinonome font family is a set of high-quality, readable bitmap fonts in 12, 14, 16, and 18 dot sizes, containing fonts for Latin1, JIS X 0201, and JIS X 0208.

## Features

- 12, 14, 16, and 18 dot fonts for Latin1, JIS X 0201, and JIS X 0208
- Includes Gothic, Mincho, and Marumoji (rounded) styles
- Supports bold and italic variants

## Requirements

- GNU awk 3.0.4 or later
- Perl 5.00503 or later

## Usage

### Installation

1. Run `./configure --with-fontdir=/usr/X11R6/lib/X11/fonts/japanese`
2. Run `make`
3. Run `make install`

Optionally, to install the `fonts.alias` file:

1. Run `make install-alias`

### Customization

1. Run `make src` to generate the source files in each subdirectory.
2. Modify the `font_src.bit` or `font_src_diff.bit` files as desired.
3. Run `make renew` and `make distclean` to clean up the source.

## License
This project is licensed under the [MIT License](LICENSE).
