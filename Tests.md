# Tests

PHP Thumb ships with two parallel test suites that mirror each other: one for the GD backend, one for the Imagick backend. Imagick tests are skipped automatically on environments that don't have `ext-imagick` loaded, so a single `phpunit` invocation works on either setup.

## Test Layout

All tests live under `tests/PHPThumb/Tests/`:

```
tests/
└── PHPThumb/Tests/
    ├── GDTest.php                       # GD constructor + format loading
    ├── LoadTest.php                     # GD load path, options, format/filename setters, remote-image flag
    ├── ImagickTest.php                  # Imagick constructor + format loading (5 formats)
    ├── ImagickLoadTest.php              # Imagick load path, options, setters, remote-image flag
    ├── ImagickOperationsTest.php        # resize / adaptive-resize* / crop / rotate / pad / options
    ├── ImagickOutputTest.php            # save() round-trip, getImageAsString(), quality, magic bytes
    ├── ImagickAdvancedTest.php          # getters/setters, format conversion, chained ops
    ├── ImagickPluginTest.php            # plugin dispatch via show(), execution order, in-plugin mutations
    ├── ImagickRemoteImageTest.php       # live URL fetching
    └── ImagickFormatCoverageTest.php    # BMP / HEIC / TIFF coverage with graceful skip
```

## Running the Suite

Via Composer scripts (provided in `composer.json`):

```bash
# Run everything (GD + Imagick, with skips on the absent backend)
composer test

# Just the GD tests
composer test:gd

# Just the Imagick tests
composer test:imagick
```

Or directly through PHPUnit:

```bash
./vendor/bin/phpunit
./vendor/bin/phpunit --testsuite=GD
./vendor/bin/phpunit --testsuite=Imagick
```

## Skip Semantics

The Imagick test files all begin with the same guard:

```php
protected function setUp(): void
{
    if (!extension_loaded('imagick'))
    {
        $this->markTestSkipped('ext-imagick is not available');
    }
    // ...
}
```

This means running the full suite on a host without Imagick is harmless — the Imagick tests are reported as skipped, not failed.

Three additional skip patterns appear in the suite:

* **`ImagickFormatCoverageTest`** — skips individual tests when `tests/resources/test.bmp`, `test.heic`, or `test.tiff` is absent. Drop real fixtures into `tests/resources/` to enable them.
* **`ImagickRemoteImageTest`** — gated behind the `RUN_NETWORK_TESTS` environment variable:
    ```bash
    RUN_NETWORK_TESTS=1 ./vendor/bin/phpunit --testsuite=Imagick
    ```
* **`ImagickRemoteImageTest`** — also gated on `allow_url_fopen` (since `Imagick::readImage()` honours it for `http://` URLs).

## Per-File Purpose

### `GDTest.php`

Verifies that the GD backend loads each of the standard fixture formats (`AVIF`, `GIF`, `JPG`, `PNG`, `WEBP`) and reports the right format string. Also covers destructor cleanup and a WEBP round-trip via `adaptiveResize()` + `getImageAsString()` + `save()`.

### `LoadTest.php`

Exercises the abstract `PHPThumb` base class through GD: getter output for `getCurrentDimensions()`, `getOptions()`, `getFormat()`, `getFileName()`; the matching setters; URL loading (sets `getIsRemoteImage()` to `true`); and the `InvalidArgumentException` thrown for missing files.

### `ImagickTest.php`

Direct Imagick counterpart of `GDTest.php`. Same five fixtures, same destructor test, same WEBP round-trip — but the JPEG fixture asserts `JPEG` instead of `JPG` because Imagick normalises `jpg` → `JPEG` internally.

### `ImagickLoadTest.php`

Direct Imagick counterpart of `LoadTest.php`. Key differences from the GD version:

* The defaults array returned by `getOptions()` includes `avifQuality` and `webpQuality`, which the GD defaults omit.
* `getFormat()` returns `'JPEG'` for the JPG fixture (Imagick normalises).
* Adds a `testIsRemoteImage()` that exercises both URL and file-path branches.

### `ImagickOperationsTest.php`

The core manipulation coverage: `resize`, `resizePercent`, `adaptiveResize` (with data providers for square / landscape / portrait / width-only / height-only), `adaptiveResizeQuadrant` (with all five quadrants, validating the documented "T/B on landscape routes through C" behavior), `adaptiveResizePercent`, `crop`, `cropFromCenter`, `rotateImage` (CW/CCW), `rotateImageNDegrees`, `pad` (default color, no-op size match, custom color), `setOptions`, and `resizeUp` on/off.

### `ImagickOutputTest.php`

Round-trips through `save()` for JPEG, PNG, WEBP, and GIF. Verifies via `getimagesize()` that each saved file has the correct `IMAGETYPE_*` magic-number constant. Also covers:

* `getImageAsString()` returns the right JPEG magic bytes (`\xFF\xD8\xFF`).
* `jpegQuality` option propagates to the encoded output.
* `save()` re-loads with the same format string.
* Saving to a non-existent directory throws `RuntimeException`.

### `ImagickAdvancedTest.php`

Coverage for the accessor surface: `getOldImage()` / `setOldImage()` / `getWorkingImage()` / `setWorkingImage()` (all return `\Imagick`), `getCurrentDimensions` / `setCurrentDimensions`, `getNewDimensions` / `setNewDimensions`, `getMaxWidth` / `setMaxHeight`, `getPercent` / `setPercent`, `getFilename` / `setFilename`, `getFormat` / `setFormat`, `getOptions`. Also tests format conversion (data-provider over JPEG/PNG/GIF/WEBP), chained `resize → rotate → crop`, and a four-times 90° rotation returning to original orientation.

### `ImagickPluginTest.php`

Confirms that plugins passed to the constructor are invoked in order by `show()`, that in-plugin mutations to the working image are visible afterward, and that the `headers_sent()` path is exercised. Uses anonymous classes implementing `PluginInterface` to keep the test self-contained.

### `ImagickRemoteImageTest.php`

Gated behind `RUN_NETWORK_TESTS=1`. Fetches `https://www.php.net/images/logos/php-logo.svg` and verifies `getIsRemoteImage()` plus resize behavior. CI environments without internet access should leave the env var unset and rely on the skip.

### `ImagickFormatCoverageTest.php`

The three "extended format" tests (BMP, HEIC, TIFF) live here instead of `ImagickTest.php` so that running the suite without the extra fixtures doesn't generate false failures — each test skips individually if its fixture is absent. To enable, drop `test.bmp`, `test.heic`, and `test.tiff` into `tests/resources/`.

## Writing Tests for Both Backends

If you add a new manipulation method, the convention is to add matching tests under `ImagickOperationsTest.php` (or a new `Imagick*Test.php` file) with the same `markTestSkipped` guard at the top of `setUp()`. This keeps the dual suites structurally identical and lets users run either backend's tests in isolation.

For tests that intentionally exercise backend-specific behavior (e.g. Imagick-only formats), use one of the existing `*Format*` or `*Coverage*` files rather than mixing it into the operations suite.