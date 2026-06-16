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