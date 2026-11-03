# Choosing a Backend: GD vs Imagick

PHP Thumb ships with two backend classes that share a single fluent API. You pick your backend with a `use` statement (or by the class name in the `new` call) and the rest of your code is unchanged.

* **`\PHPThumb\GD`** — wraps the GD extension that ships with PHP.
* **`\PHPThumb\Imagick`** — wraps the PECL Imagick extension (ImageMagick).

Both implement the abstract `\PHPThumb\PHPThumb` base class, so plugin authors and end users only ever need to know one API.

## At a Glance

|                              | GD                                                       | Imagick                                                                  |
| ---------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------ |
| PHP extension required       | `ext-gd`                                                 | `ext-imagick` (any PECL Imagick 3.x release)                             |
| Ships with stock PHP?        | Yes                                                      | No — must be installed separately                                        |
| Format support               | JPEG, PNG, GIF, WEBP, AVIF                               | JPEG, PNG, GIF, WEBP, AVIF, **BMP, HEIC, JXL, TIFF** + whatever ImageMagick was built with |
| Resampling quality           | Bilinear (good)                                          | Higher-quality filters (better)                                          |
| Rotation quality             | `imagerotate()`; black corners on non-square rotations   | `Imagick::rotateImage()`; clean corners, configurable fill color         |
| Loading from raw bytes       | ✅ (`STRING` format)                                      | ❌ (file path or URL only)                                                |
| Loading from URL             | ✅                                                       | ✅                                                                       |
| Memory profile               | Whole image in PHP memory                                | Tile-based, generally lighter for very large images                      |
| Plugin support               | ✅                                                       | ✅                                                                       |
| Option support               | Full                                                     | Most; `interlace`, `alphaMaskColor`, `preserveAlpha`, `preserveTransparency`, `transparencyMaskColor` are no-ops on this backend |
| Text rendering size          | ~25–35% larger than Imagick at the same `size` value on Linux (DPI convention difference) | Pixel-accurate; see [[GD API#text-overlay\|GD text overlay]] for the GD-side note |
| Text rotation convention     | Native `imagettftext()` — positive = CCW                 | Native `annotateImage()` — positive = CW; **the `text()` wrapper negates `angle` internally** so `'angle' => -15` means 15° clockwise on both backends |
| `text()` font warnings       | Emits `E_USER_WARNING` on bad paths before falling back  | Silently falls back via fontconfig; no warning                           |

## When to Pick GD

* You want zero extra dependencies.
* You're on shared hosting where you can't install PECL extensions.
* You need to load image bytes from a string (e.g. from a database column) without writing to disk.
* You're targeting the standard JPEG/PNG/GIF/WEBP/AVIF set.

## When to Pick Imagick

* You process BMP, HEIC, JXL, or TIFF files (camera RAW workflows, scanned documents).
* You need noticeably better downscaling quality on large source images.
* Rotation is a hot path and you can't tolerate GD's black-corner artifacts.
* Your server already has ImageMagick installed for other reasons (e.g. `convert`, `magick` CLI).

## Switching Is a One-Line Change

If you start on GD and later decide to switch backends, the migration is mechanical:

```php
// Before
$thumb = new \PHPThumb\GD($path, $opts, $plugins);

// After
$thumb = new \PHPThumb\Imagick($path, $opts, $plugins);
```

…provided you didn't rely on `STRING` format loading or on the GD-only options listed in [[Configuration]]. The same applies in reverse.

## Runtime Detection

If you want your code to be backend-agnostic (e.g. for a library that supports both), pick the backend based on what's loaded:

```php
$thumb = extension_loaded('imagick')
    ? new \PHPThumb\Imagick($path, $opts, $plugins)
    : new \PHPThumb\GD($path, $opts, $plugins);
```

This is what the bundled test suite does — it picks whichever backend has the corresponding extension loaded and skips the rest.