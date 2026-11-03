# Installation

PHP Thumb is distributed as a Composer package and requires **PHP 8.2+**.

You will need **at least one** of the following image extensions installed:

* **ext-gd** >= 2.3.2
* **ext-imagick** (any reasonably recent PECL Imagick 3.x release)

See [[Backends]] for guidance on which to pick, but for most users the GD backend is the easiest path because it ships with stock PHP.

## Via Composer (recommended)

```bash
composer require phpthumb/phpthumb
```

Then load Composer's autoloader from your entry point:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';
```

Both `ext-gd` and `ext-imagick` are listed as Composer `suggest` entries; Composer will warn you at install time if neither is loaded.

## Manual Installation

If you don't use Composer, clone the repository and wire up your own autoloader that maps `PHPThumb\` to `src/`:

```bash
git clone https://github.com/PHPThumb/PHPThumb.git
```

The relevant files live in `src/`:

* `PHPThumb.php`     — abstract base class
* `GD.php`           — GD implementation
* `Imagick.php`      — Imagick implementation
* `PluginInterface.php`
* `Plugins/Reflection.php`
* `Plugins/Trim.php`
* `Plugins/Watermark.php`

If you're not using Composer, register a PSR-4 autoloader (e.g. via `spl_autoload_register`) for the `PHPThumb\` namespace pointing to `src/`.

## Requirements

* **PHP** >= 8.2
* **ext-gd** *and/or* **ext-imagick** (at least one is required at runtime)
* **ext-fileinfo** is used internally by format detection
* **Composer** for installation and dependency management (optional, but strongly recommended)

## Format Support Matrix

| Format | GD | Imagick |
| ------ | -- | ------- |
| JPEG   | ✅ | ✅      |
| PNG    | ✅ | ✅      |
| GIF    | ✅ | ✅      |
| WEBP   | ✅ | ✅      |
| AVIF   | ✅ (PHP 8.2+ with AVIF support) | ✅ |
| BMP    | ❌ | ✅      |
| HEIC   | ❌ | ✅ (requires libheif in ImageMagick) |
| JXL    | ❌ | ✅ (requires libjxl in ImageMagick) |
| TIFF   | ❌ | ✅      |

The actual format list available on the Imagick backend depends on what your local ImageMagick build was compiled with. Run `php -r "print_r((new \Imagick())->queryFormats());"` to see the full list.