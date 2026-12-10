[Release Notes](https://github.com/PHPThumb/PHPThumb/releases)

***
# 2.5.0 — Feature expansion

This release adds a broad set of new manipulation methods to both `\PHPThumb\GD` and `\PHPThumb\Imagick`. Every new method is available on both backends and follows the existing fluent-returns-`$this` convention. No existing methods were renamed, removed, or changed.

## New methods

| Method | GD | Imagick | Description |
| ------ | -- | ------- | ----------- |
| `autoOrient()` | ✅ | ✅ | Auto-rotate based on EXIF orientation |
| `flip(string $direction = 'horizontal')` | ✅ | ✅ | Mirror horizontally, vertically, or both |
| `gamma(float $correction)` | ✅ | ✅ | Apply output gamma correction |
| `sharpen(int $amount = 50)` | ✅ | ✅ | Unsharp-mask style sharpening |
| `border(int $thickness, array\|string $color = [0, 0, 0])` | ✅ | ✅ | Add a solid-color frame |
| `roundedCorners(int $radius, array\|string\|null $fill = null)` | ✅ | ✅ | Cut the four corners with an anti-aliased arc — transparent by default, or filled with a solid colour |
| `text(string $text, string $position = 'bottom-right', array $options = [])` | ✅ | ✅ | Render text with font/color/size/alignment/shadow/stroke/background |
| `grayscale()` | ✅ | ✅ | Convenience: desaturate |
| `brightness(int $level)` | ✅ | ✅ | Convenience: brightness adjust |
| `contrast(int $level)` | ✅ | ✅ | Convenience: contrast adjust |
| `blur(int\|float $amount = 1)` | ✅ | ✅ | Convenience: Gaussian blur |
| `pixelate(int $blockSize = 10)` | ✅ | ✅ | Convenience: pixelate effect |
| `edgeDetect()` | ✅ | ✅ | Convenience: edge-detect filter |
| `emboss()` | ✅ | ✅ | Convenience: emboss filter |
| `smooth(int $level = 1)` | ✅ | ✅ | Convenience: smoothing pass |
| `setQualityPreset(string $preset)` | ✅ | ✅ | Apply a named quality preset (`off`/`max`/`high`/`medium`/`low`) |

The convenience wrappers are thin aliases over `imageFilter()` for the GD backend and the corresponding Imagick methods for the Imagick backend — they exist to make chainable, discoverable code without forcing callers to remember the IMG_FILTER_* vs Imagick::FILTER_* constant split.

## New plugins

| Plugin | GD | Imagick | Description |
| ------ | -- | ------- | ----------- |
| `Plugins\Vignette(int $amount = 60, int $radius = 50, array\|string $color = '#000000', string $shape = 'ellipse')` | ✅ | ✅ | Darken the edges of the image with a smooth analytic falloff — identical pixels on both backends, alpha untouched |

See [[Plugins - Vignette]] for the details.

## New default option keys

The default `getOptions()` array on both backends now includes:

* `sharpenAmount` (int, default `50`) — strength passed to `sharpen()` when called without an argument.
* `textFont` (string|null, default `null`) — default TTF path used by `text()` when no per-call font is given.
* `textDefaultSize` (int, default `12`) — fallback font size for `text()`.

The Imagick backend additionally includes:

* `jxlQuality` (int|null, default `90`) — JPEG XL output quality. Independent of `jpegQuality`; see [Output quality](#output-quality) below.

These are additive — no existing key was renamed or removed. Code that does strict equality on `getOptions()` output (i.e. test assertions) will need to be updated to include the new keys.

## Output quality

Every format now has its own independent quality option, and both `show()` and `save()` apply it:

| Option | GD | Imagick | Default | Controls |
| ------ | -- | ------- | ------- | -------- |
| `jpegQuality` | ✅ | ✅ | `100` | JPEG output quality |
| `webpQuality` | ✅ | ✅ | `100` | WebP output quality |
| `avifQuality` | ✅ | ✅ | `100` | AVIF output quality |
| `jxlQuality` | ❌ | ✅ | `90` | JPEG XL output quality |

**The 0–100 scale is not interchangeable between codecs.** Each maps it onto a different internal parameter:

| Format | Codec parameter | Notes |
| ------ | --------------- | ----- |
| JPEG | libjpeg quantization table scale | `100` is still **lossy** (DCT rounding, chroma subsampling) |
| WebP | libwebp VBR quality target | `100` is still **lossy** |
| AVIF | AV1 quantizer (0–63, inverted) | `100` selects quantizer `0` — **mathematically lossless** |
| JXL | libjxl `distance` (inverted) | `100` selects distance `0` — **mathematically lossless** |

Because the curves differ, `quality 80` in JPEG and `quality 80` in JXL are two different things that merely share an integer. At comparable perceptual quality, typical file sizes rank roughly `JXL ≈ AVIF < WebP < JPEG`. This is why `jxlQuality` is a separate option and deliberately does **not** fall back to `jpegQuality` — reusing one format's setting for another silently mis-sets the encoder.

### Quality presets

Because the raw numbers aren't comparable, a small table of presets ships with the library, picking per-codec values that produce a comparable *perceptual* result:

```php
$thumb = new \PHPThumb\Imagick('photo.jpg');
$thumb->setQualityPreset('medium')
      ->resize(800, 0)
      ->save('photo.webp', 'WEBP');
```

Or via the constructor / `setOptions()`:

```php
$thumb = new \PHPThumb\Imagick('photo.jpg', ['qualityPreset' => 'medium']);
```

| Preset | jpeg | webp | avif | jxl | Meaning |
| ------ | ---- | ---- | ---- | --- | ------- |
| `off` | `null` | `null` | `null` | `null` | No quality applied; each codec's own default |
| `max` | `100` | `100` | `100` | `100` | Maximum quality each codec offers |
| `high` | `90` | `88` | `65` | `90` | Visually near-lossless |
| `medium` | `80` | `78` | `50` | `78` | Good quality; typical for web delivery |
| `low` | `65` | `62` | `35` | `62` | Aggressive compression; small files |

The top tier is named **`max`**, not `lossless` — JPEG and WebP remain lossy at their maximum quality; only AVIF and JXL can reach true lossless.

The preset is expanded **before** your own options, so an explicit per-format value always wins:

```php
$thumb = new \PHPThumb\Imagick('photo.jpg', [
    'qualityPreset' => 'low',
    'jpegQuality'   => 92,   // overrides the preset for JPEG only
]);
```

Preset names are matched case-insensitively after trimming (`'MAX'`, `' Max '` both work); an unknown name throws `\InvalidArgumentException`.

### `null` means "codec default"

All four quality options accept `null`, which means "apply no quality setting" and leaves the codec's own default in place. This is **not** the same as a quality of `0`:

* **GD** — `null` maps to the `-1` sentinel that `imagejpeg()`, `imagewebp()` and `imageavif()` accept for "use the default".
* **Imagick** — `null` skips the `setImageCompressionQuality()` call entirely.

### JPEG XL output

JPEG XL is the successor to JPEG and is supported on the Imagick backend. It has its own quality option because its encoder parameter is not interchangeable with JPEG's:

```php
$thumb = new \PHPThumb\Imagick('photo.jpg', ['jxlQuality' => 90]);
$thumb->resize(1200, 0)->save('photo.jxl', 'JXL');
```

Note that `jxlQuality` defaults to `90` rather than `100`: at `100`, ImageMagick's JXL coder selects distance `0`, which produces lossless output and disproportionately large files.

## New examples

Seventeen new [examples](https://github.com/PHPThumb/PHPThumb/wiki/Examples) added under `examples/`:

* `auto_orient.php`
* `flip_horizontal.php` / `flip_vertical.php` / `flip_both.php`
* `sharpen.php`
* `gamma.php`
* `border.php` / `border_thick.php`
* `rounded_corners.php`
* `vignette.php`
* `text_basic.php` / `text_styled.php` / `text_multiline.php` / `text_rotation.php`
* `advanced_filters.php` / `filter_incantations.php`
* `quality_preset.php`
* `save_jxl.php` *(Imagick only — GD has no JPEG XL codec)*

Each follows the existing `$backend` switch pattern and works with both backends, except `save_jxl.php`, which is pinned to Imagick.

## Tests

New `GD*.php` and a parallel `Imagick*.php` cover the new methods. Both classes mirror each other (so each feature is exercised on both backends) and follow the existing skip semantics for Imagick.

## Migration from 2.4

There are **no breaking changes** to method signatures — code written against 2.4 continues to work unchanged on 2.5. Adjustments to be aware of:

* Update strict `getOptions()` equality checks in tests to include `sharpenAmount`, `textFont`, `textDefaultSize` (both backends) and `jxlQuality` (Imagick only).
* If you were relying on `jpegQuality` also governing JXL output on the Imagick backend, set `jxlQuality` explicitly — the two are now independent, and `jxlQuality` defaults to `90`.
* Quality options are now honoured by `show()` as well as `save()`. Previously, streamed output silently ignored them.
* The quality options now accept `null` ("use the codec's default"), which is distinct from a quality of `0`.

***

# 2.4.0 — Imagick backend

PHP Thumb now ships with a second backend, `\PHPThumb\Imagick`, alongside the existing `\PHPThumb\GD`. The two classes share an identical fluent API — switching backends is a one-line change at the `new` call.

**Highlights:**

* New `\PHPThumb\Imagick` class with the full set of manipulation methods (`resize`, `adaptiveResize*`, `crop`, `cropFromCenter`, `rotateImage*`, `pad`, `imageFilter`, `show`, `save`, `getImageAsString`).
* Additional format support: **BMP, JXL, TIFF**, plus anything else your local ImageMagick build was compiled with.
* Higher-quality resampling and rotation than the GD backend.
* All bundled plugins ([[Plugins - Reflection|Plugins---Reflection]], [[Plugins - Trim|Plugins---Trim]], [[Plugins - Watermark|Plugins---Watermark]]) auto-dispatch to the matching backend branch.
* Watermark plugin now accepts a `GD|Imagick` instance as the watermark source — previously GD-only.
* New [[Backends]] wiki page with a side-by-side comparison and decision guide.
* `ext-gd` is no longer a hard Composer requirement; both `ext-gd` and `ext-imagick` are listed as `suggest` entries. At least one must be present at runtime.
* Test suite mirrors the GD test files (`ImagickTest`, `ImagickOperationsTest`, `ImagickOutputTest`, `ImagickAdvancedTest`, `ImagickPluginTest`, `ImagickRemoteImageTest`, `ImagickFormatCoverageTest`, `ImagickLoadTest`). Tests skip cleanly when ext-imagick is missing.
* New `composer test:gd` and `composer test:imagick` scripts.

**Breaking changes:**

* `Watermark::__construct()` now type-hints `GD|Imagick` for `$wm` instead of accepting only `GD`. Pass a `\PHPThumb\GD` (or `\PHPThumb\Imagick`) instance, not a raw file path or `\GdImage`.
* `\PHPThumb\Imagick` does **not** support the GD-style `STRING` format (loading from raw bytes). Use the GD backend or write the bytes to a temp file.
* Several GD-only options (`interlace`, `alphaMaskColor`, `preserveAlpha`, `preserveTransparency`, `transparencyMaskColor`) are no-ops on the Imagick backend. See [[Configuration]].

**Upgrade notes:**

Existing code that uses `\PHPThumb\GD` exclusively will continue to work unchanged. To opt into the Imagick backend, change `\PHPThumb\GD` to `\PHPThumb\Imagick` at the instantiation site and ensure `ext-imagick` is loaded.

***

# History & Origins

The landscape of PHP image manipulation is defined by two distinct lineages that share a similar name but serve different architectural purposes. Understanding this split clarifies why two separate packages exist on Packagist today: phpThumb (James Heinrich) and PHPThumb (phpthumb).

## The Two Lineages

### 1. The Original `phpThumb` (James Heinrich)
*   **Origin:** Created by **James Heinrich** circa **2003–2004**.
*   **Nature:** A procedural script (`phpThumb.php`) designed primarily for **on-the-fly resizing via URL parameters** (e.g., `phpThumb.php?src=image.jpg&w=100`). It functions as a standalone engine often called directly by the web server.
*   **Versioning:** Follows a continuous linear progression (1.x → 1.7.x → 1.9.x).
*   **Modern Status:** Still actively maintained today as [`james-heinrich/phpthumb`](https://packagist.org/packages/james-heinrich/phpthumb) on Packagist.

### 2. The `PHPThumb` Library (The TimThumb Evolution)
*   **Origin (2007–2008):** The code originated internally at **Category4 Media**, written by **Tim McDaniels** and **Darren Hoyt**. It was built as a lightweight, streamlined alternative to James Heinrich's script, specifically to handle dynamic thumbnails for the *Mimbo Pro* WordPress theme. Originally named **TimThumb**, it was open-sourced on Google Code in 2009.
*   **The Fork & Rebranding (2009):** Recognizing the potential for a broader application beyond WordPress, the user **masterexploder** forked the TimThumb codebase. The goal was to refactor the procedural script into a formal **PHP 5.3+ Object-Oriented Library**.
    *   **The Reset:** To signify this architectural shift from a simple script to a robust library, versioning was reset to **1.0-pre** on January 2, 2009.
*   **Modern Status:** Evolved into a general-purpose image manipulation library used programmatically (`$thumb = new PHPThumb()`), distinct from the URL-based execution of its ancestors. Available as [`phpthumb/phpthumb`](https://packagist.org/packages/phpthumb/phpthumb) (and various forks) on Packagist.

## Summary of Evolution

| Era | Project Name | Key Developer | Architecture | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **2003–2004** | `phpThumb` | James Heinrich | Procedural Script | General purpose, URL-based resizing. |
| **2007–2008** | `TimThumb` | Tim McDaniels | Procedural Script | Lightweight, WordPress-specific resizing. |
| **2009** | `PHPThumb` | masterexploder | **OOP Library** | Refactored TimThumb into a modern PHP 5.3+ library. |
| **2010–Present** | `PHPThumb` | Community | **OOP Library** | Standard for programmatic image manipulation in PHP apps. |
| **2024–Present** | `PHPThumb` | Community | **OOP Library, dual backend** | Added Imagick backend alongside GD, sharing a unified fluent API. |