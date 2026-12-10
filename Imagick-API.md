# Imagick API Reference

This page documents the public API of the `\PHPThumb\Imagick` class. The `\PHPThumb\GD` class shares the same surface; see [[GD API]] for GD-specific notes.

The Imagick backend is a thin fluent wrapper around the PECL Imagick extension (which itself wraps ImageMagick). Its public method list is intentionally identical to `\PHPThumb\GD` so you can swap backends by changing a single line.

For usage examples see [[Basic Usage]]. For guidance on when to choose Imagick over GD, see [[Backends]].

## Constructor

```php
public function __construct(string $file_name, array $options = [], array $plugins = [])
```

* `$file_name` — absolute path to a local image, or a URL.
* `$options`   — associative array of [library options](Configuration).
* `$plugins`   — list of `\PHPThumb\PluginInterface` instances to run on `show()`, `save()` and `getImageAsString()`.

Throws:

* `\RuntimeException` if `ext-imagick` is not loaded.
* `\InvalidArgumentException` if the file (or URL) cannot be found.
* `\Exception` if the image cannot be read, if the format cannot be detected, or if the local ImageMagick build does not support the detected format.

> **Note:** Unlike the GD backend, the Imagick backend does **not** accept a binary string of image bytes. The `STRING` format is GD-only. To load raw bytes with Imagick, write them to a temp file first or fetch from a URL.

## Manipulation Methods

### Resize

#### `resize(int $max_width = 0, int $max_height = 0): Imagick`
Best-fit resize into the given box using `Imagick::thumbnailImage()`. `0` leaves that dimension unconstrained. Respects `resizeUp`.

#### `resizePercent(int $percent = 0): Imagick`
Uniform scale by a percentage (1–100).

#### `adaptiveResize(int $width, int $height): Imagick`
Resize to cover the target box, then crop the overflow from the center. Throws `\InvalidArgumentException` if both dimensions are zero.

#### `adaptiveResizePercent(int $width, int $height, int $percent = 50): Imagick`
Like `adaptiveResize()`, but the crop position is controlled by `$percent` on a 1–100 scale (1 = top/left, 100 = bottom/right, 50 = center). Throws `\InvalidArgumentException` if `$width` is zero.

#### `adaptiveResizeQuadrant(int $width, int $height, string $quadrant = 'C'): Imagick`
Like `adaptiveResize()`, but the crop is taken from a specific quadrant: `T`, `B`, `L`, `R`, or `C` (default). Throws `\InvalidArgumentException` if `$width` is zero.

> **Note:** the crop rectangle is derived from the geometry of the *resized* image and clamped to its bounds, and the reported current dimensions are read back from the image afterwards — so they always describe the pixels that are actually there. Passing `0` for one dimension leaves that axis unconstrained rather than cropping it to nothing.

### Crop

#### `crop(int $start_x, int $start_y, int $crop_width, int $crop_height): Imagick`
Vanilla crop from explicit coordinates using `Imagick::cropImage()`. Coordinates are clamped to the source image bounds.

#### `cropFromCenter(int $crop_width, ?int $crop_height = 0): Imagick`
Crop from the center. Passing only `$crop_width` produces a square crop.

### Rotate

#### `rotateImage(string $direction = 'CW'): Imagick`
Rotates 90° clockwise (`'CW'`) or counter-clockwise (anything else).

#### `rotateImageNDegrees(int $degrees): Imagick`
Rotates by an arbitrary angle in degrees using `Imagick::rotateImage()`. The background fill color is taken from the `alphaMaskColor` option (default white), so there are no black-corner artifacts. Unlike the GD backend, this method is always available — there is no `imagerotate()`-style runtime check.

### Filter

#### `imageFilter(int $filter, int|float|bool $arg1 = false, int|float|bool $arg2 = false, int|float|bool $arg3 = false, int|float|bool $arg4 = false): Imagick`

> **Changed:** this method no longer wraps `Imagick::filter()`. ImageMagick 7 removed the underlying `MagickFilterImage()` API, and ext-imagick 3.5+ consequently dropped both `Imagick::filter()` and the `Imagick::FILTER_*` constants — the previous implementation raised a fatal *Call to undefined method* on any modern build. The filter family is now re-implemented on primitives that exist in **both** ImageMagick 6 and 7.

| Legacy filter | Constant | Implementation |
|---|---|---|
| `POINT` | `FILTER_POINT` | no-op (IM6's PointFilter copies each pixel onto itself) |
| `EDGE DETECT` | `FILTER_EDGEDETECT` | `Imagick::edgeImage()` |
| `EMBOSS` | `FILTER_EMBOSS` | `Imagick::embossImage()` |
| `GAUSSIAN` | `FILTER_GAUSSIAN` | `Imagick::gaussianBlurImage()` |
| `UNSHARP` | `FILTER_UNSHARP` | `Imagick::sharpenImage()` |
| `SOBEL`, `PREWITT`, `ROBERTS`, `LAPLACE`, `LAPLACE_ROBERTS`, `OCTAGON` | `FILTER_*` | `Imagick::convolveImage()` with a 3×3 kernel |
| `CELLULAR` | `FILTER_CELLULAR` | **rejected** — no ImageMagick 7 equivalent |

**Constants.** The historical ImageMagick 6 `MagickFilterTypes` ids are published as `FILTER_*` class constants on `\PHPThumb\Imagick` (0–12), so code migrating from `Imagick::FILTER_SOBEL` to `\PHPThumb\Imagick::FILTER_SOBEL` keeps the same numeric semantics. Note that the *global* `Imagick::FILTER_*` constants do not exist on ext-imagick 3.5+ — always use the library's constants.

```php
$thumb->imageFilter(\PHPThumb\Imagick::FILTER_SOBEL);
```

`\PHPThumb\Imagick::legacyFilterIds()` returns the list of filter ids that `imageFilter()` actually emulates (11 ids — every legacy filter except `UNDEFINED` and `CELLULAR`).

**Arguments.** Up to four optional numeric arguments may be passed. `false` means *"not supplied"* and the argument is omitted from the list forwarded to the underlying call.

| Argument | Meaning |
|---|---|
| `$arg1` | radius — used by `EDGEDETECT`, `EMBOSS`, `GAUSSIAN`, `UNSHARP` |
| `$arg2` | sigma — used by `EMBOSS`, `GAUSSIAN`, `UNSHARP` |
| `$arg3`, `$arg4` | reserved; currently unused |

Defaults are radius `1.0` and sigma `1.0`. The pure-convolution filters ignore both. The parameter types are `int|float|bool` (widened from `bool`) so that numeric arguments survive PHP's coercive typing — a `bool`-typed parameter would silently turn `2` into `true`.

```php
$thumb->imageFilter(\PHPThumb\Imagick::FILTER_GAUSSIAN, 3, 3); // radius 3, sigma 3
```

**Errors:**

* `\InvalidArgumentException` for `FILTER_CELLULAR` (no IM7 equivalent) and for any unknown filter id — including `FILTER_UNDEFINED` (0).
* `\RuntimeException` if a convolution kernel cannot be applied by either the native or the PHP path.

**Convolution portability.** `Imagick::convolveImage()` changed signature twice (ext-imagick ≤ 3.6 takes a matrix, ≥ 3.7 takes an `ImagickKernel`), and on some builds (e.g. ext-imagick 3.8.1 with ImageMagick 7.1.2) a kernel constructed from a PHP matrix comes back empty. When the native path is unusable, `imageFilter()` falls back to a pure-PHP convolution (`exportImagePixels()` / `importImagePixels()`), which is deterministic and produces the same result on every build.

### Orientation

#### `autoOrient(): Imagick`
Calls `Imagick::autoOrient()` to rotate/mirror the image based on its EXIF orientation tag. The Imagick extension handles this natively without needing `ext-exif` separately. The current dimensions are refreshed after the operation. A no-op for images with no orientation tag (`ORIENTATION_UNDEFINED` / `ORIENTATION_TOPLEFT`).

Because `Imagick::autoOrient()` resets the orientation tag to `TOPLEFT` as a side effect, the operation is idempotent — calling it twice never rotates twice.

```php
$thumb = new \PHPThumb\Imagick('phone.heic');
$thumb->autoOrient()->resize(800, 0)->show();
```

### Flip

#### `flip(string $direction = 'horizontal'): Imagick`
Mirrors the image using `Imagick::flopImage()` (horizontal), `Imagick::flipImage()` (vertical), or both.

* `'horizontal'` (alias `'h'`, `'lr'`) — default
* `'vertical'` (alias `'v'`, `'tb'`)
* `'both'` (alias `'hv'`)

Throws `\InvalidArgumentException` for unknown directions.

```php
$thumb->flip();             // horizontal
$thumb->flip('vertical');   // upside-down
$thumb->flip('both');       // 180° equivalent
```

### Gamma Correction

#### `gamma(float $correction): Imagick`
Adjusts the output gamma via `Imagick::gammaImage()`. Values < 1 darken, > 1 brighten. Realistic sRGB adjustment is in the `0.5`–`2.0` range.

```php
$thumb->gamma(1.5);   // brighten
$thumb->gamma(0.7);   // darken
```

### Sharpen

#### `sharpen(?int $amount = null): Imagick`
Sharpens via `Imagick::sharpenImage()`. `$amount` (0–100) is mapped to a Gaussian sigma in `[0, 2]` (sigma = amount / 100 × 2). A radius of `1.0` is used.

When `$amount` is `null` — i.e. the method is called without an argument — the **`sharpenAmount` option** supplies the strength (default `50`). An explicit argument always wins over the option.

```php
$thumb->setOptions(['sharpenAmount' => 80]);
$thumb->sharpen();      // sigma ~1.6

$thumb->sharpen(80);    // sigma ~1.6
```

Calls with `$amount === 0` (or a `sharpenAmount` option of `0`) are skipped (no-op). Throws `\InvalidArgumentException` for amounts outside 0–100, or for an out-of-range `sharpenAmount` option.

> **Backend difference:** the two backends sharpen with different algorithms. Imagick uses a Gaussian-style sharpen (`Imagick::sharpenImage()`), while GD uses an unsharp-mask style 3×3 convolution. Both preserve flat regions, but the exact pixel response differs — don't expect byte-identical output from the two backends at the same `$amount`.

### Border

#### `border(int $thickness, array|string $color = [0, 0, 0]): Imagick`
Adds a solid-color frame of `$thickness` pixels. Internally builds a fresh `\Imagick` canvas filled with the border color and composites the original in the center. Dimensions grow by `2 * $thickness` in both axes.

`$color` accepts a hex string (`'#FF8800'`, `'#f80'`, `'FF8800'`, `'0xFF8800'`) or an `[r, g, b]` / `[r, g, b, a]` array. Throws `\InvalidArgumentException` for a negative thickness or a malformed colour.

> **Backend difference:** the frame is composited onto an **opaque** canvas, so the transparency of a PNG source is lost — the transparent regions in the centre become the border colour. The GD backend preserves the alpha channel of a PNG source instead.

```php
$thumb->border(10);                  // 10px black frame
$thumb->border(4, '#FFFFFF');        // 4px white frame
$thumb->border(2, [200, 200, 200]);  // 2px light-grey frame
```

### Rounded Corners

#### `roundedCorners(int $radius, array|string|null $fill = null): Imagick`
Cuts the four corners of the image with an anti-aliased quarter-circle arc of `$radius` pixels. The image dimensions are unchanged.

By default the cut-out area becomes **transparent**. Pass a `$fill` colour to paint the corners instead — the fill is composited *underneath* the image, so the result stays fully opaque.

`$fill` accepts:

- `null` (the default) — transparent corners
- An `[r, g, b]` array (e.g. `[255, 128, 0]`)
- A hex string — 3, 6 or 8 digits, with or without a leading `#`, and with an optional `0x` prefix

```php
$thumb->roundedCorners(30);                  // transparent corners
$thumb->roundedCorners(30, '#FFFFFF');       // opaque white corners
$thumb->roundedCorners(30, [200, 200, 200]); // opaque light-grey corners
```

The arc is anti-aliased analytically: each pixel is sampled at its centre and its signed distance to the arc is turned into a coverage value, so the edge fades smoothly instead of stair-stepping. The two backends agree to within one 8-bit alpha step.

The radius is **clamped** to half of the smaller image dimension, so the four corner blocks can never overlap. A radius of `0` is a no-op. Throws `\InvalidArgumentException` for a negative radius or a malformed colour.

> **Backend difference:** the transparent mode writes only the alpha channel of the corner blocks, so the RGB values underneath are left byte-for-byte untouched. Imagick keeps the transparency through **GIF** output, where GD loses it — so rounded corners in a GIF need the fill mode on GD but not on Imagick.

> **Backend difference — JPEG output.** JPEG has no alpha channel. Without a fill, Imagick shows black in the cut-out area; with a fill, the corners are painted and stay visible.

### Text Overlay

#### `text(string $text, string $position = 'bottom-right', array $options = []): Imagick`
Renders `$text` onto the image using `ImagickDraw`.

**Position keywords** — same 9-grid + aliases as the GD backend (see [text overlay](./GD-API#text-overlay)).

**Options** — identical to the GD backend (size, color, font, angle, offsetX, offsetY, align, alpha, lineHeight, shadow, stroke, background). All options are honored identically across both backends.

**Imagick-specific notes:**

* **`font`** accepts three shapes (matching the GD backend's font resolution strategy):
  1. Explicit TTF file path — used directly if the file exists. If the file doesn't exist, the backend silently falls back to fontconfig (Imagick does not emit `E_USER_WARNING` like GD does).
  2. fontconfig family name (no `/`, no file extension) — resolved via `fc-match`. Examples: `'sans-serif'`, `'DejaVu Sans'`, `'Liberation Serif'`.
  3. Imagick built-in font name — `'Courier'`, `'Helvetica'`, `'Times'`, etc. **Built-in fonts cannot be stroked reliably** — pass a TTF if you need stroke.
* **`size`** is in pixels (matches Imagick's `setFontSize()` semantics).
* **`angle`** — the Imagick backend negates this value internally before passing it to `annotateImage()`, so positive angles produce counter-clockwise rotation (same direction as the GD backend). This is a library-level convention to keep the API consistent across backends, since Imagick's native convention is the opposite.

**Draw order, per line:**

1. **Background pill** — drawn once around the full multi-line block.
2. **Shadow** — separate `annotateImage()` call with a shadow-only `ImagickDraw`.
3. **Stroke** — separate `annotateImage()` call with a transparent-fill, stroke-only `ImagickDraw` (using `setStrokeWidth()`). Combining fill + stroke in a single call is unreliable across Imagick versions when fill alpha < 1.0.
4. **Main text** — final `annotateImage()` call with the main fill `ImagickDraw`, no stroke.

**Multi-line metrics:**

Identical to GD: probe-based font measurement (`'Hgjpqy0123456789'`), measured `ascender + descender` with a 30% buffer + `2 × stroke_w` compensation. Lines never overlap regardless of input string.

```php
// Built-in font, simple caption
$thumb->text('PHPThumb', 'bottom-right', [
    'size'   => 14,
    'color'  => '#FFFFFF',
    'shadow' => ['enabled' => true],
]);

// TTF with stroke, shadow, rotation, and background pill
$thumb->text('SALE', 'center', [
    'font'       => '/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf',
    'size'       => 48,
    'color'      => '#FF0000',
    'angle'      => -15,
    'shadow'     => ['enabled' => true, 'color' => '#000000', 'offsetX' => 3, 'offsetY' => 3],
    'stroke'     => ['enabled' => true, 'color' => '#FFFFFF', 'width' => 2],
    'background' => ['enabled' => true, 'color' => '#000000', 'padding' => 12, 'alpha' => 75],
]);
```

**Backend parity note:** the GD and Imagick backends use opposite native rotation conventions. To preserve a consistent API, the Imagick backend negates `angle` internally, so `'angle' => -15` produces a 15° clockwise rotation on both backends. See [the GD text overlay](./GD-API#text-overlay) for the full option reference.

**Known backend difference:** the GD backend renders text noticeably larger than Imagick at the same `size` value (typically ~25–35% larger on Linux, due to different DPI conventions in how each backend interprets the size). If you need pixel-identical output, scale the `size` value per backend in your calling code.

### Advanced Filter Wrappers

These are chainable, cross-backend convenience wrappers. They map onto native Imagick methods; they do **not** use the removed `Imagick::filter()`.

| Method | Underlying Imagick method |
|--------|---------------------------|
| `grayscale(): Imagick` | `modulateImage(100, 0, 100)` (saturation = 0) |
| `brightness(int $level): Imagick` | `modulateImage(100 + $level, 100, 100)` |
| `contrast(int $level): Imagick` | `contrastImage($level)` |
| `blur(int\|float $amount = 1): Imagick` | `gaussianBlurImage(0, $amount)` |
| `pixelate(int $block_size = 10): Imagick` | scale-down + scale-up via `scaleImage()` |
| `edgeDetect(): Imagick` | `edgeImage(1)` |
| `emboss(): Imagick` | `embossImage(0, 1)` |
| `smooth(int $level = 1): Imagick` | `gaussianBlurImage(max(0.5, $level), 1)` |

```php
$thumb->grayscale()->smooth(3);
$thumb->pixelate(8);
$thumb->edgeDetect()->contrast(-20);
```

> **Backend difference:** `brightness()`, `contrast()` and `smooth()` map onto different native operations in each backend — GD uses `IMG_FILTER_BRIGHTNESS` / `IMG_FILTER_CONTRAST` / `IMG_FILTER_SMOOTH`, Imagick uses `modulateImage()` / `contrastImage()` / `gaussianBlurImage()`. The direction of the effect matches, but the magnitude is not calibrated between the two, so a given `$level` is not equally strong on both backends.

For Imagick-specific magic not covered by the wrappers (e.g. `sepiaToneImage()`, `oilPaintImage()`, `vignetteImage()`), call the underlying `\Imagick` methods directly through `getOldImage()`.

### Pad

#### `pad(int $width, int $height, array $color = [255, 255, 255]): Imagick`
Centers the current image on a canvas of the given dimensions, filling the surrounding area with `$color` (RGB array), using `Imagick::newImage()` and `Imagick::compositeImage()`.

### Output

#### `show(bool $raw_data = false): Imagick`
Outputs the image directly to the browser. Sends the appropriate `Content-Type` header unless `$raw_data` is `true`. **Plugins are executed automatically before output.** Throws `\RuntimeException` if headers have already been sent (and we're not running on the CLI).

The MIME type is derived from `Imagick::getImageFormat()` and mapped through the library's alias table, so builds that report a delegate alias still emit the correct type — `JPE` → `image/jpeg`, `TIF` → `image/tiff`, `JPEGXL` → `image/jxl`, `DIB` → `image/bmp`, `PICON` → `image/x-icon`, `MSVG`/`SVGZ` → `image/svg+xml`. Explicit entries exist for AVIF, BMP, GIF, HEIC, HEIF, JPEG, JXL, PNG, TIFF, WEBP, ICO and SVG; any other format your ImageMagick build recognises falls back to `image/<format>`.

#### `save(string $file_name, ?string $format = null): Imagick`
Writes the image to disk. `$format` is optional — if omitted, the source format is preserved (or whatever format a plugin set via `setFormat()`). The format name is normalised before use, so `'jpg'` writes a JPEG and `'jpegxl'` writes JPEG XL. **Plugins are executed automatically before write.** Throws `\RuntimeException` if the destination directory isn't writable (and `correctPermissions` can't fix it).

Unlike the GD backend, `save()` does not validate `$format` against a fixed list — it's passed straight through to ImageMagick, which will throw if it doesn't recognise the format. See the [format support matrix](./Installation#format-support-matrix) for what your build supports.

#### `getImageAsString(): string`
Returns the encoded image bytes as a string (via `Imagick::getImagesBlob()`) — useful for database storage or `<img>` data URIs. **Plugins are executed automatically** before the blob is produced.

> **The plugin stack runs at most once per instance.** `show()`, `save()` and `getImageAsString()` all execute it, but only the first of those to be called actually runs the plugins — the later calls write or stream the image the plugins already produced. Without this guard a watermark would be composited twice when you both stream and save the same thumbnail. The same rule applies to the GD backend.

## Getters / Setters

The accessor list is identical to `\PHPThumb\GD`, with the obvious type substitution (`\Imagick` instead of `\GdImage`).

| Getter                                  | Setter                                  | Returns                |
| --------------------------------------- | --------------------------------------- | ---------------------- |
| `getFileName(): string`                 | `setFileName(string): Imagick`          | Image path             |
| `getFormat(): string`                   | `setFormat(string): Imagick`            | `AVIF`/`GIF`/`JPEG`/…  |
| `getIsRemoteImage(): bool`              | —                                       | `true` if the image was loaded from a URL, `false` otherwise |
| `getCurrentDimensions(): array`         | `setCurrentDimensions(array): Imagick`  | `['width' => …, 'height' => …]` |
| `getNewDimensions(): array`             | `setNewDimensions(array): Imagick`      | Calculated target dims |
| `getMaxWidth(): int`                    | `setMaxWidth(int): Imagick`             | Max width              |
| `getMaxHeight(): int`                   | `setMaxHeight(int): Imagick`            | Max height             |
| `getPercent(): int`                     | `setPercent(int): Imagick`              | Percent resize value   |
| `getOptions(): array`                   | `setOptions(array): Imagick`            | Option array           |
| `getOldImage(): \Imagick`               | `setOldImage(\Imagick): static`         | Underlying Imagick object |
| `getWorkingImage(): \Imagick`           | `setWorkingImage(\Imagick): static`     | Work-in-progress Imagick object |

## Backend-Specific Notes

* The `interlace`, `preserveAlpha`, `preserveTransparency`, and `transparencyMaskColor` options are no-ops on this backend — see [[Configuration]]. `alphaMaskColor` **is** used: it supplies the background fill for `rotateImageNDegrees()`.
* `setImageOpacity()` was removed in PECL Imagick 3.8.0; the bundled [Watermark plugin](Plugins---Watermark) uses `evaluateImage()` with `EVALUATE_MULTIPLY` on the alpha channel instead, so you don't need to do anything special.
* Imagick instances must be explicitly destroyed for prompt memory release; the class destructor handles this for `getOldImage()` and `getWorkingImage()`, but if you call `setOldImage()` with your own `\Imagick` instance you retain ownership of it.
* The text overlay's `angle` option is negated internally before being passed to `annotateImage()`, so the documented "positive = CCW" convention holds across both backends despite Imagick's opposite native convention.
* The global `Imagick::FILTER_*` constants are unavailable on ext-imagick 3.5+; use the library's `\PHPThumb\Imagick::FILTER_*` constants with `imageFilter()`.
* **JPEG XL is supported** — unlike GD, this backend can both decode and encode it, and carries a `jxlQuality` option (default `90`) that the quality presets populate.
* **`sharpenAmount` is accepted but not read.** The option exists in the defaults for both backends, but `sharpen()` takes its strength from its own `$amount` parameter; the option has no effect. Pass the amount to the method instead.
* **Plugins run once per instance** across `show()`, `save()` and `getImageAsString()`; see the [Output](#output) section.
