<h1 align="center">
  <img src=".github/atelier-text.svg" alt="Atelier Text">
</h1>

<p align="center">Convert text to SVG paths in PHP.</p>

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.4%2B-e8657f?labelColor=14141c">
  <img alt="Version" src="https://img.shields.io/packagist/v/atelier/text?label=Version&labelColor=14141c&color=e8657f">
  <img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/ateliersvg/text/CI.yml?branch=main&label=Tests&labelColor=14141c&color=e8657f">
  <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-13-e8657f?labelColor=14141c">
  <img alt="PHPStan" src="https://img.shields.io/badge/PHPStan-max-e8657f?labelColor=14141c">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-e8657f?labelColor=14141c">
</p>

```php
use Atelier\Text\SvgText;

echo SvgText::fromFile(__DIR__.'/fonts/Inter-Regular.woff2')
    ->svg('Atelier', size: 56)
    ->toString();
```

<p align="center">
  <img src="docs/images/outline-word.svg" width="240" alt="Atelier drawn as seven filled glyph outlines">
</p>

**[Paths](#paths) · [Glyph groups](#glyph-groups) · [Fonts](#fonts) ·
[WOFF2 demo](#woff2-demo) · [Documentation](#documentation)**

## Installation

```bash
composer require atelier/text
```

Requires PHP 8.4 or later and `ext-mbstring`. Composer installs `alto/font` to load fonts
and `atelier/svg` to build SVG documents.

For **WOFF2** files, install `ext-brotli` or the `brotli` command-line tool.
See [Installation](docs/installation.md#woff2-needs-a-brotli-decoder).

## SVG output

### Paths

Use `path()` to combine glyph outlines into a single path. PHP reads the font
when creating the outlines. Anyone opening the SVG can see the lettering without the font.

```php
$path = SvgText::fromFile(__DIR__.'/fonts/Inter-Regular.woff2')
    ->path('OUTLINE', size: 44, letterSpacing: 6);

echo $path->d();
```

<p align="center">
  <img src="docs/images/spacing-none.svg" width="204" alt="OUTLINE with natural letter spacing">
  <img src="docs/images/spacing-letter.svg" width="240" alt="OUTLINE with six extra units between adjacent letters">
</p>

Adding six units to each gap makes OUTLINE 36 units wider. Use `$path->advanceWidth` to
position the next word. See [Path data](docs/outlines.md).

### Glyph groups

Each glyph in the opening SVG has its own group with a `data-char` attribute.
Pass `idPrefix: 'headline'` to `svg()` to target individual letters from CSS.
See [SVG documents](docs/documents.md).

## Fonts

Load a file directly or search a directory by family and weight.

```php
use Alto\Font\FontFinder;
use Alto\Font\FontQuery;

$finder = FontFinder::fromDirectories(__DIR__.'/fonts');

$query = FontQuery::family('Inter')
    ->weight(400);

$font = SvgText::fromFinder($finder, $query);
$path = $font->path('Hello', size: 72);
```

Choose a font that covers the characters in your text. The built-in mapper reads
one glyph per Unicode code point from left to right.

For kerning, ligatures or bidirectional text, use a [custom shaper](docs/shaping.md)
to supply positioned glyphs.

## WOFF2 demo

```bash
php examples/woff2-demo.php
```

The demo uses the bundled Inter font and writes `examples/output/woff2/index.html`.

## Documentation

- [Check font and WOFF2 requirements](docs/installation.md)
- [Create your first outline](docs/getting-started.md)
- [Find a font by family and weight](docs/fonts.md)
- [Adjust glyph positions and spacing](docs/outlines.md)
- [Create an SVG document](docs/documents.md)
- [Explore text shaping](docs/shaping.md)

[Full documentation](https://ateliersvg.com/text/)

## Contributing

[Report a bug or suggest a feature](https://github.com/ateliersvg/text/issues/new)
or [open a pull request](https://github.com/ateliersvg/text/pulls).

Run the checks before submitting a change.

```bash
composer qa
```

Please add tests for your changes and update the documentation where needed.

## License

Atelier Text is released under the [MIT License](LICENSE).
