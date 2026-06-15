# Installation

PHP Thumb is distributed as a Composer package and requires **PHP 8.2+** with the **GD extension** (>= 2.3.2).

## Via Composer (recommended)

```bash
composer require phpthumb/phpthumb
```

Then load Composer's autoloader from your entry point:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';
```

## Manual Installation

If you don't use Composer, clone the repository and wire up your own autoloader that maps `PHPThumb\` to `src/PHPThumb/`:

```bash
git clone https://github.com/PHPThumb/PHPThumb.git
```

The relevant files live in `src/PHPThumb/`:

* `PHPThumb.php`     — abstract base class
* `GD.php`           — GD implementation
* `PluginInterface.php`
* `Plugins/Reflection.php`
* `Plugins/Trim.php`
* `Plugins/Watermark.php`

If you're not using Composer, register a PSR-4 autoloader (e.g. via `spl_autoload_register`) for the `PHPThumb\` namespace pointing to `src/PHPThumb/`.

## Requirements

* **PHP** >= 8.2
* **ext-gd** >= 2.3.2, with support for the formats you intend to process (JPEG, PNG, GIF, WEBP, AVIF)
* **ext-fileinfo** is used internally by format detection
* **Composer** for installation and dependency management (optional, but strongly recommended)