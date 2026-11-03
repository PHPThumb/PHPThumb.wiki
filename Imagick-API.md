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
* `$plugins`   — list of `\PHPThumb\PluginInterface` instances to run on `show()`/`save()`.

Throws `\RuntimeException` if `ext-imagick` is not loaded, `\Exception` if the file doesn't exist, the format can't be detected, or the local ImageMagick build doesn't support the format.

> **Note:** Unlike the GD backend, the Imagick backend does **not** accept a binary string of image bytes. The `STRING` format is GD-only. To load raw bytes with Imagick, write them to a temp file first or fetch from a URL.

## Manipulation Methods

### Resize

#### `resize(int $max_width = 0, int $max_height = 0): Imagick`
Best-fit resize into the given box using `Imagick::thumbnailImage()`. `0` leaves that dimension unconstrained. Respects `resizeUp`.

#### `resizePercent(int $percent): Imagick`
Uniform scale by a percentage (1–100).

#### `adaptiveResize(int $width, int $height): Imagick`
Resize to cover the target box, then crop the overflow from the center. Throws `\InvalidArgumentException` if both dimensions are zero.

#### `adaptiveResizePercent(int $width, int $height, int $percent = 50): Imagick`
Like `adaptiveResize()`, but the crop position is controlled by `$percent` on a 1–100 scale (1 = top/left, 100 = bottom/right, 50 = center). Throws `\InvalidArgumentException` if either dimension is zero.

#### `adaptiveResizeQuadrant(int $width, int $height, string $quadrant = 'C'): Imagick`
Like `adaptiveResize()`, but the crop is taken from a specific quadrant: `T`, `B`, `L`, `R`, or `C` (default). Throws `\InvalidArgumentException` if either dimension is zero.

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

#### `imageFilter(int $filter, bool $arg1 = false, bool $arg2 = false, bool $arg3 = false, bool $arg4 = false): Imagick`
Wraps `Imagick::filter()`. Up to four filter-specific arguments can be passed. Unlike the GD backend, this call does not raise on missing functions — Imagick is a PECL extension and the methods are always present.

The Imagick filter constants mirror the GD ones (`Imagick::FILTER_*` instead of `IMG_FILTER_*`) but the numeric values line up, so most GD-style filter code works without modification. See the [PHP manual for Imagick::filter](https://www.php.net/manual/en/imagick.filter.php) for the full list.

### Orientation

#### `autoOrient(): Imagick`
Calls `Imagick::autoOrient()` to rotate/mirror the image based on its EXIF orientation tag. The Imagick extension handles this natively without needing `ext-exif` separately. The current dimensions are refreshed after the operation.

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

#### `sharpen(int $amount = 50): Imagick`
Sharpens via `Imagick::sharpenImage()`. `$amount` (0–100) is mapped to a Gaussian sigma in `[0, 2]` (sigma = amount / 100 × 2). A radius of `1.0` is used. Calls with `$amount === 0` are skipped (no-op).

```php
$thumb->sharpen();      // default 50 → sigma ~1.0
$thumb->sharpen(80);    // sigma ~1.6
```

### Border

#### `border(int $thickness, array|string $color = [0, 0, 0]): Imagick`
Adds a solid-color frame of `$thickness` pixels. Internally builds a fresh `\Imagick` canvas filled with the border color and composites the original in the center. Dimensions grow by `2 * $thickness` in both axes.

```php
$thumb->border(10);                  // 10px black frame
$thumb->border(4, '#FFFFFF');        // 4px white frame
$thumb->border(2, [200, 200, 200]);  // 2px light-grey frame
```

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

These are chainable, cross-backend convenience wrappers. The Imagick backend uses native Imagick methods rather than `Imagick::filter()` where appropriate.

| Method | Underlying Imagick method |
|--------|---------------------------|
| `grayscale(): Imagick` | `modulateImage(100, 0, 100)` (saturation = 0) |
| `brightness(int $level): Imagick` | `modulateImage(100 + $level, 100, 100)` |
| `contrast(int $level): Imagick` | `contrastImage($level)` |
| `blur(int\|float $amount = 1): Imagick` | `gaussianBlurImage(0, $amount)` |
| `pixelate(int $blockSize = 10): Imagick` | scale-down + scale-up via `scaleImage()` |
| `edgeDetect(): Imagick` | `edgeImage(1)` |
| `emboss(): Imagick` | `embossImage(0, 1)` |
| `smooth(int $level = 1): Imagick` | `gaussianBlurImage($level, 1)` |

```php
$thumb->grayscale()->smooth(3);
$thumb->pixelate(8);
$thumb->edgeDetect()->contrast(-20);
```

For Imagick-specific magic not covered by the wrappers (e.g. `sepiaToneImage()`, `oilPaintImage()`, `vignetteImage()`), call the underlying `\Imagick` methods directly through `getOldImage()`.

### Pad

#### `pad(int $width, int $height, array $color = [255, 255, 255]): Imagick`
Centers the current image on a canvas of the given dimensions, filling the surrounding area with `$color` (RGB array), using `Imagick::newImage()` and `Imagick::compositeImage()`.

### Output

#### `show(bool $raw_data = false): Imagick`
Outputs the image directly to the browser. Sends the appropriate `Content-Type` header unless `$raw_data` is `true`. Plugins are executed automatically before output. Throws `\RuntimeException` if headers have already been sent (and we're not running on the CLI).

The MIME type is derived from `Imagick::getImageFormat()` and includes entries for AVIF, GIF, JPEG, PNG, WEBP, BMP, HEIC, JXL, and TIFF (plus any other format your ImageMagick build recognizes — defaults to `image/<format>`).

#### `save(string $file_name, ?string $format = null): Imagick`
Writes the image to disk. `$format` is optional — if omitted, the source format is preserved. Plugins are executed automatically before write. Throws `\RuntimeException` if the destination directory isn't writable (and `correctPermissions` can't fix it).

Unlike the GD backend, `save()` does not validate `$format` against a fixed list — it's passed straight through to ImageMagick, which will throw if it doesn't recognize the format. See the [format support matrix](./Installation#format-support-matrix) for what your build supports.

#### `getImageAsString(): string`
Returns the encoded image bytes as a string (via `Imagick::getImagesBlob()`) — useful for database storage or `<img>` data URIs.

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

* The `interlace`, `alphaMaskColor`, `preserveAlpha`, `preserveTransparency`, and `transparencyMaskColor` options are no-ops on this backend — see [[Configuration]].
* `setImageOpacity()` was removed in PECL Imagick 3.8.0; the bundled [Watermark plugin](Plugins---Watermark) uses `evaluateImage()` with `EVALUATE_MULTIPLY` on the alpha channel instead, so you don't need to do anything special.
* Imagick instances must be explicitly destroyed for prompt memory release; the class destructor handles this for `getOldImage()` and `getWorkingImage()`, but if you call `setOldImage()` with your own `\Imagick` instance you retain ownership of it.
* The text overlay's `angle` option is negated internally before being passed to `annotateImage()`, so the documented "positive = CCW" convention holds across both backends despite Imagick's opposite native convention.