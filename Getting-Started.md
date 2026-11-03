# Getting Started

Once PHP Thumb is installed (see [[Installation]]), you're ready to start manipulating images.

## Including the Library

With Composer:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';
```

That's all you need — PSR-4 autoloading takes care of the rest.

## Choosing a Backend

PHP Thumb exposes two backend classes. They have the same public API; the only difference is which PHP image extension they wrap.

* `\PHPThumb\GD` — uses `ext-gd`. Ships with PHP, no extra setup, broadly compatible.
* `\PHPThumb\Imagick` — uses `ext-imagick` (ImageMagick). Higher-quality resampling, additional formats (BMP, HEIC, JXL, TIFF), better rotation.

You select the backend by which class you instantiate. There is no runtime flag or configuration toggle.

See [[Backends]] for a full comparison.

## Creating a PHP Thumb Object

Pick the backend and instantiate it directly. The constructor accepts the path to an image, an optional options array, and an optional list of plugins:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

// GD backend
$thumb = new \PHPThumb\GD('/path/to/image.jpg');

// Imagick backend
// $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');
```

The constructor will:

1. Verify that the file exists (or that the URL is well-formed).
2. Detect the format (via `getimagesize()` for local files, `finfo` for some Imagick paths, etc.).
3. Verify that the chosen backend supports that format.
4. Load the image into memory.

Any failure throws an exception, so wrap construction in a `try/catch`:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

try {
    $thumb = new \PHPThumb\GD('/path/to/image.jpg');
} catch (\Exception $e) {
    // handle error here however you'd like
}
```

If you instantiate the wrong backend for your environment (e.g. `\PHPThumb\Imagick` when `ext-imagick` is not loaded), the constructor will throw a `\RuntimeException` explaining what's missing.

## Loading From a Binary String

If you have raw image bytes (e.g. from a database or `file_get_contents()`), pass them directly as the filename argument to the GD backend:

```php
<?php
$data = file_get_contents('https://example.com/image.jpg'); // raw bytes

$thumb = new \PHPThumb\GD($data);
$thumb->resize(200, 200);
$thumb->show();
```

> **Note:** Loading directly from a binary string is **only supported by the GD backend** today. The Imagick backend requires a file path or a URL it can resolve. Fetch the bytes yourself and write them to a temp file, or use the URL form below.

> **Note:** Loading directly from a URL is **not** supported by `file_get_contents()`-style calls. Both backends accept URLs as the filename argument — they internally handle remote fetches differently (GD uses `getimagesize()` + `imagecreatefrom*()`, Imagick uses `Imagick::readImage()`).

## Plugins

To use one or more plugins, pass them as the third constructor argument. They will be executed automatically when you call `show()` or `save()`:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use PHPThumb\GD;
use PHPThumb\Plugins\Reflection;

$thumb = new GD('logo.png', [], [
    new Reflection(50, 50, 80, true, '#FFFFFF')
]);

$thumb->resize(400, 0)->show();
```

The same plugin list works with `\PHPThumb\Imagick` — plugins dispatch internally based on the active backend. See [[Plugins]] for the bundled plugin list.

## Options

You can customize library behavior by passing an associative array of options as the second constructor argument:

```php
<?php
$options = [
    'resizeUp'    => true,
    'jpegQuality' => 85,
];

$thumb = new \PHPThumb\GD('/path/to/image.jpg', $options);
// or
// $thumb = new \PHPThumb\Imagick('/path/to/image.jpg', $options);
```

Only the keys you supply are overridden — defaults are kept for everything else. Options are **per-instance** and do not persist between PHPThumb objects.

The full list of options lives on the [[Configuration]] page. Most options are honored identically by both backends; the few that differ are noted there.

## Next Steps

Head over to [[Basic Usage]] for hands-on examples of resizing, cropping, rotating, and saving. The full set of runnable scripts lives in [[Examples]], and the [[Tests]] page documents how to run the dual backend test suites.

For text overlay specifically (font/color/size/alignment/shadow/stroke/background), start with [text overlay in the GD API](./GD-API#text-overlay) — the option reference is identical for both backends, and cross-backend parity notes (rotation direction, font size conventions, font resolution) are documented inline.