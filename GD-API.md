# GD API Reference

This page documents the public API of the `\PHPThumb\GD` class. The `\PHPThumb\Imagick` class shares the same surface; see [[Imagick API]] for Imagick-specific notes.

For usage examples see [[Basic Usage]].

## Constructor

```php
public function __construct(string $file_name, array $options = [], array $plugins = [])
```

* `$file_name` — absolute path to a local image, a binary string of image bytes (auto-detected via the `STRING` format), or a URL.
* `$options`   — associative array of [[Configuration|library options]].
* `$plugins`   — list of `\PHPThumb\PluginInterface` instances to run on `show()`/`save()`.

Throws `\RuntimeException` if `ext-gd` is not loaded, `\Exception` if the file doesn't exist, the format can't be detected, or GD doesn't support the format.

## Manipulation Methods

### Resize

#### `resize(int $max_width = 0, int $max_height = 0): GD`
Best-fit resize into the given box. `0` leaves that dimension unconstrained. Respects `resizeUp`.

#### `resizePercent(int $percent): GD`
Uniform scale by a percentage (1–100).

#### `adaptiveResize(int $width, int $height): GD`
Resize to cover the target box, then crop the overflow from the center. Throws `\InvalidArgumentException` if both dimensions are zero.

#### `adaptiveResizePercent(int $width, int $height, int $percent = 50): GD`
Like `adaptiveResize()`, but the crop position is controlled by `$percent` on a 1–100 scale (1 = top/left, 100 = bottom/right, 50 = center). Throws `\InvalidArgumentException` if either dimension is zero.

#### `adaptiveResizeQuadrant(int $width, int $height, string $quadrant = 'C'): GD`
Like `adaptiveResize()`, but the crop is taken from a specific quadrant: `T`, `B`, `L`, `R`, or `C` (default). Throws `\InvalidArgumentException` if either dimension is zero.

### Crop

#### `crop(int $start_x, int $start_y, int $crop_width, int $crop_height): GD`
Vanilla crop from explicit coordinates. Coordinates are clamped to the source image bounds.

#### `cropFromCenter(int $crop_width, ?int $crop_height = 0): GD`
Crop from the center. Passing only `$crop_width` produces a square crop.

### Rotate

#### `rotateImage(string $direction = 'CW'): GD`
Rotates 90° clockwise (`'CW'`) or counter-clockwise (anything else).

#### `rotateImageNDegrees(int $degrees): GD`
Rotates by an arbitrary angle in degrees. Throws `\RuntimeException` if `imagerotate()` isn't available.

### Filter

#### `imageFilter(int $filter, bool $arg1 = false, bool $arg2 = false, bool $arg3 = false, bool $arg4 = false): GD`
Wraps GD's `imagefilter()`. Up to four filter-specific arguments can be passed. Throws `\RuntimeException` if `imagefilter()` isn't available or the underlying call fails.

Supported filters include `IMG_FILTER_GRAYSCALE`, `IMG_FILTER_NEGATE`, `IMG_FILTER_BRIGHTNESS`, `IMG_FILTER_CONTRAST`, `IMG_FILTER_COLORIZE`, `IMG_FILTER_EDGEDETECT`, `IMG_FILTER_EMBOSS`, `IMG_FILTER_GAUSSIAN_BLUR`, `IMG_FILTER_SELECTIVE_BLUR`, `IMG_FILTER_MEAN_REMOVAL`, `IMG_FILTER_SMOOTH`, `IMG_FILTER_PIXELATE`, etc. See the [PHP manual](https://www.php.net/manual/en/function.imagefilter.php) for the complete list.

### Orientation

#### `autoOrient(): GD`
Reads the EXIF orientation tag from JPEG/TIFF/HEIC inputs and rotates/mirrors the image so it displays upright. No-op if:

* `ext-exif` is not loaded
* The image has no EXIF block
* The orientation tag is `1` (normal) or absent

Throws no exceptions — all failures degrade to a no-op. The Imagick equivalent uses `Imagick::autoOrient()`, which is built into the extension.

Handles all eight EXIF orientation cases:

| Tag | Operation |
|-----|-----------|
| 1 | (none) |
| 2 | mirror horizontal |
| 3 | rotate 180° |
| 4 | mirror vertical |
| 5 | mirror horizontal + rotate 270° CW |
| 6 | rotate 90° CW |
| 7 | mirror horizontal + rotate 90° CW |
| 8 | rotate 270° CW |

Idempotent — calling twice never double-rotates.

```php
$thumb = new \PHPThumb\GD('phone.jpg');
$thumb->autoOrient()->resize(800, 0)->show();
```

### Flip

#### `flip(string $direction = 'horizontal'): GD`
Mirrors the image. `$direction` is one of:

* `'horizontal'` (alias `'h'`, `'lr'`) — mirror left ↔ right (default)
* `'vertical'` (alias `'v'`, `'tb'`) — mirror top ↔ bottom
* `'both'` (alias `'hv'`) — mirror both axes (equivalent to 180° rotation)

Throws `\InvalidArgumentException` for unknown directions. Throws `\RuntimeException` if `imageflip()` is not available (very old GD builds).

```php
$thumb->flip();             // horizontal
$thumb->flip('vertical');   // upside-down
$thumb->flip('both');       // 180° equivalent
```

### Gamma Correction

#### `gamma(float $correction): GD`
Adjusts the output gamma via `imagegammacorrect()`. Input gamma is assumed to be `1.0` (sRGB). Values < 1 darken the image, > 1 brighten. Realistic sRGB adjustment is in the `0.5`–`2.0` range.

```php
$thumb->gamma(1.5);   // brighten
$thumb->gamma(0.7);   // darken
```

### Sharpen

#### `sharpen(int $amount = 50): GD`
Sharpens the image using an unsharp-mask style 3×3 convolution. `$amount` ranges from `0` (no sharpening) to `100` (strong sharpening). The default `50` produces a moderate, perceptually pleasant result.

```php
$thumb->sharpen();      // default 50
$thumb->sharpen(80);    // aggressive
```

### Border

#### `border(int $thickness, array|string $color = [0, 0, 0]): GD`
Adds a solid-color frame of `$thickness` pixels around the image. `$color` may be an `[r, g, b]` array or a hex string (`'#FF8800'`, with or without the leading `#`).

The image dimensions grow by `2 * $thickness` in both axes. Alpha is preserved for PNG sources.

```php
$thumb->border(10);                  // 10px black frame
$thumb->border(4, '#FFFFFF');        // 4px white frame
$thumb->border(2, [200, 200, 200]);  // 2px light-grey frame
```

### Text Overlay

#### `text(string $text, string $position = 'bottom-right', array $options = []): GD`
Renders `$text` onto the image.

**Position keywords** (9-grid + aliases):

| String | Anchor |
|--------|--------|
| `'top-left'`, `'northwest'` | upper-left corner |
| `'top'`, `'north'`, `'top-center'` | top-center |
| `'top-right'`, `'northeast'` | upper-right corner |
| `'left'`, `'west'`, `'center-left'` | left-center |
| `'center'` | center |
| `'right'`, `'east'`, `'center-right'` | right-center |
| `'bottom-left'`, `'southwest'` | lower-left corner |
| `'bottom'`, `'south'`, `'bottom-center'` | bottom-center |
| `'bottom-right'`, `'southeast'` | lower-right corner |

**Options:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `size` | `int` | `12` | Font size in points |
| `color` | `string\|array` | `'#FFFFFF'` | Hex string or `[r, g, b]` |
| `font` | `string\|null` | `null` | Path to TTF file. If `null` or `imagettftext()` is unavailable, falls back to GD built-in fonts |
| `angle` | `float` | `0` | Rotation in degrees |
| `offsetX` | `int` | `10` | Padding from horizontal anchor |
| `offsetY` | `int` | `10` | Padding from vertical anchor |
| `align` | `string` | `'center'` | `'left'` / `'center'` / `'right'` per-line horizontal alignment |
| `alpha` | `int` | `100` | Text opacity (0–100) |
| `shadow` | `array` | `['enabled' => false]` | Drop shadow: keys `enabled`, `color`, `offsetX`, `offsetY`, `blur` |
| `stroke` | `array` | `['enabled' => false]` | Outline: keys `enabled`, `color`, `width`. **Requires a TTF font** (`imagettftext()` performs stroke internally). |
| `background` | `array` | `['enabled' => false]` | Background pill: keys `enabled`, `color`, `padding`, `alpha` |

```php
// Simple caption
$thumb->text('© 2025 Acme', 'bottom-right', [
    'size'  => 14,
    'color' => '#FFFFFF',
    'shadow' => ['enabled' => true],
]);

// TTF + stroke
$thumb->text('Brand', 'top-left', [
    'font'   => '/path/to/brand.ttf',
    'size'   => 36,
    'color'  => '#222222',
    'stroke' => ['enabled' => true, 'color' => '#FFFFFF', 'width' => 2],
]);
```

### Advanced Filter Wrappers

These thin wrappers around `imageFilter()` make chainable, discoverable code without forcing callers to remember the `IMG_FILTER_*` constant names.

| Method | GD constant | Notes |
|--------|-------------|-------|
| `grayscale(): GD` | `IMG_FILTER_GRAYSCALE` | |
| `brightness(int $level): GD` | `IMG_FILTER_BRIGHTNESS` | `$level` range -255..255 |
| `contrast(int $level): GD` | `IMG_FILTER_CONTRAST` | `$level` range -100..100 |
| `blur(int $amount = 1): GD` | `IMG_FILTER_GAUSSIAN_BLUR` | `$amount` is forwarded to `imagefilter()` |
| `pixelate(int $blockSize = 10): GD` | `IMG_FILTER_PIXELATE` | |
| `edgeDetect(): GD` | `IMG_FILTER_EDGEDETECT` | |
| `emboss(): GD` | `IMG_FILTER_EMBOSS` | |
| `smooth(int $level = 1): GD` | `IMG_FILTER_SMOOTH` | `$level` range -10..10 |

```php
// Muted preview: desaturate + soften
$thumb->grayscale()->smooth(3);

// "Incognito mode" blur for previews
$thumb->pixelate(8);

// Dramatic edge-detected poster
$thumb->edgeDetect()->contrast(-20);
```

For GD-specific magic not covered by the wrappers (e.g. `IMG_FILTER_MEAN_REMOVAL`, `IMG_FILTER_COLORIZE`), call `imageFilter()` directly with the native constant.


### Pad

#### `pad(int $width, int $height, array $color = [255, 255, 255]): GD`
Centers the current image on a canvas of the given dimensions, filling the surrounding area with `$color` (RGB array).

### Output

#### `show(bool $raw_data = false): GD`
Outputs the image directly to the browser. Sends the appropriate `Content-Type` header unless `$raw_data` is `true`. Plugins are executed automatically before output. Throws `\RuntimeException` if headers have already been sent (and we're not running on the CLI).

#### `save(string $file_name, ?string $format = null): GD`
Writes the image to disk. `$format` is optional — if omitted, the source format is preserved. Plugins are executed automatically before write. Throws `\InvalidArgumentException` for unknown formats, `\RuntimeException` if the destination directory isn't writable (and `correctPermissions` can't fix it).

Valid `$format` values: `AVIF`, `GIF`, `JPEG`, `JPG`, `PNG`, `WEBP`.

#### `getImageAsString(): string`
Returns the encoded image bytes as a string — useful for database storage or `<img>` data URIs.

## Getters / Setters

Most internal state is exposed via typed accessors, primarily so plugins can read and mutate the current image, dimensions, and options.

| Getter                                  | Setter                                  | Returns                |
| --------------------------------------- | --------------------------------------- | ---------------------- |
| `getFileName(): string`                 | `setFileName(string): GD`               | Image path             |
| `getFormat(): string`                   | `setFormat(string): GD`                 | `AVIF`/`GIF`/`JPEG`/…  |
| `getIsRemoteImage(): bool`              | —                                       | `true` if the image was loaded from a URL, `false` otherwise |
| `getCurrentDimensions(): array`         | `setCurrentDimensions(array): GD`       | `['width' => …, 'height' => …]` |
| `getNewDimensions(): array`             | `setNewDimensions(array): GD`           | Calculated target dims |
| `getMaxWidth(): int`                    | `setMaxWidth(int): GD`                  | Max width              |
| `getMaxHeight(): int`                   | `setMaxHeight(int): GD`                 | Max height             |
| `getPercent(): int`                     | `setPercent(int): GD`                   | Percent resize value   |
| `getOptions(): array`                   | `setOptions(array): GD`                 | Option array           |
| `getOldImage(): GdImage`                | `setOldImage(GdImage): static`          | Underlying GD resource |
| `getWorkingImage(): GdImage`            | `setWorkingImage(GdImage): static`      | Work-in-progress GD resource |