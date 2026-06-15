# Getting Started

Once PHP Thumb is installed (see [[Installation]]), you're ready to start manipulating images.

## Including the Library

With Composer:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';
```

That's all you need — PSR-4 autoloading takes care of the rest.

## Creating a PHP Thumb Object

Instantiate the GD implementation directly. The constructor accepts the path to an image, an optional options array, and an optional list of plugins:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
```

The constructor will:

1. Verify that the file exists.
2. Detect the format via `getimagesize()`.
3. Verify that your GD build supports that format.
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

## Loading From a Binary String

If you have raw image bytes (e.g. from a database or `file_get_contents()`), pass them directly as the filename argument. The library detects this case automatically via the `STRING` format:

```php
<?php
$data = file_get_contents('https://example.com/image.jpg'); // raw bytes

$thumb = new \PHPThumb\GD($data);
$thumb->resize(200, 200);
$thumb->show();
```

> **Note:** Loading directly from a URL is **not** supported. Fetch the bytes yourself first (e.g. via `file_get_contents()` or `curl`) and pass the resulting string in.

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

See [[Plugins]] for the bundled plugin documentation, and [[Plugin Development]] to write your own.

## Options

You can customize library behavior by passing an associative array of options as the second constructor argument:

```php
<?php
$options = [
    'resizeUp'    => true,
    'jpegQuality' => 85,
];

$thumb = new \PHPThumb\GD('/path/to/image.jpg', $options);
```

Only the keys you supply are overridden — defaults are kept for everything else. Options are **per-instance** and do not persist between `GD` objects.

The full list of options lives on the [[Configuration]] page.

## Next Steps

Head over to [[Basic Usage]] for hands-on examples of resizing, cropping, rotating, and saving.