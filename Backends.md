# Choosing a Backend: GD vs Imagick

PHP Thumb ships with two backend classes that share a single fluent API. You pick your backend with a `use` statement (or by the class name in the `new` call) and the rest of your code is unchanged.

* **`\PHPThumb\GD`** — wraps the GD extension that ships with PHP.
* **`\PHPThumb\Imagick`** — wraps the PECL Imagick extension (ImageMagick).

Both implement the abstract `\PHPThumb\PHPThumb` base class, so plugin authors and end users only ever need to know one API. Each constructor throws a `RuntimeException` if its extension is not loaded.

## At a Glance

|                                           | GD                                                                                                                       | Imagick                                                                                                                                                |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| PHP extension required                    | `ext-gd`                                                                                                                 | `ext-imagick` (PECL Imagick 3.x; ImageMagick 6 or 7)                                                                                                   |
| Ships with stock PHP?                     | Yes (bundled; still has to be enabled)                                                                                   | No — must be installed separately                                                                                                                      |
| Format support                            | AVIF, GIF, JPEG, PNG, WEBP (as reported by `gd_info()`)                                                                  | JPEG, PNG, GIF, WEBP, AVIF, **BMP, HEIC/HEIF, JXL, TIFF** + whatever ImageMagick was built with                                                        |
| Output formats                            | AVIF, GIF, JPEG/JPG, PNG, WEBP                                                                                           | Any format ImageMagick can write                                                                                                                       |
| Resampling quality                        | `imagecopyresampled()` — bilinear (good)                                                                                 | `thumbnailImage()` — ImageMagick's higher-quality filters (better)                                                                                     |
| Rotation quality                          | `imagerotate()` with a hard-coded black fill — black corners on non-square rotations                                     | `Imagick::rotateImage()` — clean corners, fill colour configurable via `alphaMaskColor`                                                                |
| `autoOrient()`                            | JPEG only, and only when `ext-exif` is loaded                                                                            | Native, for any EXIF-carrying format (JPEG, TIFF, HEIC)                                                                                                |
| `imageFilter()` constants                 | PHP's `IMG_FILTER_*`                                                                                                     | `PHPThumb\Imagick::FILTER_*` — the legacy ImageMagick 6 ids, re-implemented for IM6/IM7                                                                |
| Loading from raw bytes                    | ✅ `imagecreatefromstring()`                                                                                              | ✅ `readImageBlob()`                                                                                                                                    |
| Loading from URL                          | ✅                                                                                                                        | ✅                                                                                                                                                      |
| Memory profile                            | Whole image in PHP memory                                                                                                | Generally lighter for very large images                                                                                                                |
| Plugin support                            | ✅                                                                                                                        | ✅                                                                                                                                                      |
| Option support                            | Full                                                                                                                     | Most; `interlace`, `preserveAlpha`, `preserveTransparency` and `transparencyMaskColor` are no-ops on this backend                                      |
| Quality options                           | `avifQuality`, `jpegQuality`, `webpQuality`                                                                              | The same, plus `jxlQuality`                                                                                                                            |
| Text rendering size                       | ~25–35% larger than Imagick at the same `size` value on Linux (GD2 treats `size` as points and scales by the font's DPI) | Pixel-accurate; see [[GD API#text-overlay\|GD text overlay]] for the GD-side note                                                                      |
| Text rotation convention                  | Native `imagettftext()` — positive = CCW                                                                                 | Native `annotateImage()` — positive = CW; **the `text()` wrapper negates `angle` internally** so `'angle' => -15` means 15° clockwise on both backends |
| `text()` font warnings                    | Emits `E_USER_WARNING` on bad paths before falling back                                                                  | Silently falls back via fontconfig; no warning                                                                                                         |
| `text()` with no usable font              | Falls back to the built-in bitmap font                                                                                   | Throws a `RuntimeException`                                                                                                                            |
| Rounded-corner transparency in GIF output | Lost — GD re-quantises a true-colour image back to a palette                                                             | Preserved                                                                                                                                              |
| Vignette output                           | Identical to Imagick — both run the same analytic falloff                                                                 | Identical to GD — both run the same analytic falloff                                                                                                  |

## When to Pick GD

* You want zero extra dependencies (GD ships with PHP; ImageMagick does not).
* You're on shared hosting where you can't install PECL extensions.
* You need to load image bytes from a string (e.g. from a database column) without writing to disk.
* You're targeting the standard JPEG/PNG/GIF/WEBP/AVIF set.
* You need the `interlace` option (progressive output), which Imagick ignores.
* You need `border()` with a per-pixel alpha value.
* You want `autoOrient()` to leave non-JPEG files untouched.

## When to Pick Imagick

* You process BMP, HEIC/HEIF, JXL or TIFF files (camera RAW workflows, scanned documents).
* You need noticeably better downscaling quality on large source images.
* Rotation is a hot path and you can't tolerate GD's black-corner artifacts.
* You need EXIF auto-orientation for formats other than JPEG.
* You need to write an output format GD cannot encode.
* Your server already has ImageMagick installed for other reasons (e.g. `convert`, `magick` CLI).

## Switching Is a One-Line Change

If you start on GD and later decide to switch backends, the migration is mechanical:

```php
// Before
$thumb = new \PHPThumb\GD($path, $opts, $plugins);

// After
$thumb = new \PHPThumb\Imagick($path, $opts, $plugins);
```

Raw-byte loading works on both backends, so it is no longer a blocker. Before switching, check the backend-specific notes — most notably the `imageFilter()` constants, the `brightness()` / `contrast()` / `blur()` argument ranges, `border()` alpha, and the text `size` / `lineHeight` defaults. The same applies in reverse.

## Runtime Detection

If you want your code to be backend-agnostic (e.g. for a library that supports both), pick the backend based on what's loaded:

```php
$thumb = extension_loaded('imagick')
    ? new \PHPThumb\Imagick($path, $opts, $plugins)
    : new \PHPThumb\GD($path, $opts, $plugins);
```

The check is mandatory rather than optional, because each constructor throws a `RuntimeException` when its extension is absent. Plugins are created after the backend has been chosen (the `Watermark` plugin takes a `\PHPThumb\GD` or `\PHPThumb\Imagick` instance as its watermark source), so plugin objects should be constructed accordingly.