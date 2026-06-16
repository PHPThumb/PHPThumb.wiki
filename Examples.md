# Examples

The `examples/` directory contains 16 runnable PHP scripts that demonstrate each piece of the library. Most work with **both** `\PHPThumb\GD` and `\PHPThumb\Imagick`; two are GD-only for reasons explained in [[#GD-only examples|GD-only examples]] below.

## Running the Examples

All examples assume the project's standard layout (i.e. `vendor/` is at the repo root, `examples/` and `tests/` are siblings). To run one from the command line:

```bash
php examples/resize_basic.php > /tmp/out.jpg
```

Examples that call `show()` write the resulting image to stdout. The save-related ones write to disk. Browser-friendly examples assume you serve the project through a web server with PHP enabled and visit the URL directly.

## The `$backend` Switch

Every portable example picks its backend with a single line near the top:

```php
// Pick your backend: PHPThumb\GD (default) or PHPThumb\Imagick.
$backend = PHPThumb\GD::class;
// $backend = PHPThumb\Imagick::class;
```

The rest of the script instantiates `new $backend(...)` instead of hardcoding a class. To try the same example on the other backend, comment out one line and uncomment the other. Both classes share an identical fluent API, so nothing else changes.

See [[Backends]] for guidance on which to pick. Plugins auto-dispatch internally, so a plugin-using example like `reflection.php` or `trim.php` works on either backend without any change beyond the `$backend` switch.

## The Examples

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `crop_basic.php` | Crop from explicit `x, y, width, height` | Either |
| `crop_basic_fromstring.php` | Load raw bytes, manipulate, emit both debug view and a `data:` URI | **GD only** ⚠️ |
| `crop_fromcenter.php` | Center-crop to a fixed `width × height` | Either |
| `crop_pad.php` | Pad onto a colored canvas (`[192, 212, 45]`) | Either |
| `image_filter.php` | Built-in image filter (`IMG_FILTER_COLORIZE`) | **GD only** ⚠️ |
| `reflection.php` | Bundled `Reflection` plugin in front of `adaptiveResize()` | Either |
| `remote_image_resize.php` | Load directly from a URL, then resize | Either |
| `resize_adaptive.php` | Cover a target box, then crop the overflow from the center | Either |
| `resize_adaptive_quadrant.php` | Adaptive resize anchored to a specific quadrant (T/B/L/R/C) | Either |
| `resize_basic.php` | Best-fit resize into a fixed box | Either |
| `resize_percentage.php` | Uniform resize by percentage | Either |
| `rotate_advanced.php` | Rotate by an arbitrary number of degrees | Either |
| `rotate_basic.php` | Rotate 90° CW or CCW | Either |
| `save_differentformat.php` | Save to a format other than the source (JPEG → PNG) | Either |
| `trim.php` | Bundled `Trim` plugin (`TBLR` sides) | Either |
| `watermark.php` | Bundled `Watermark` plugin, scaled and overlaid | Either |

## GD-only Examples

Two examples are pinned to GD via a forced `$backend = PHPThumb\GD::class;` plus a header comment block explaining why. If you flip them to Imagick without reading the header, you'll get a runtime error.

### `crop_basic_fromstring.php`

This is the canonical "load from a database column / data URI" pattern. The GD backend detects that the input is raw bytes (rather than a file path or URL) by trying `getimagesize()` on it, and routes to `imagecreatefromstring()`. The Imagick backend doesn't do this — it always tries to resolve the input as a path.

To get the same behavior with Imagick, write the bytes to a temp file first or fetch from a URL:

```php
$tmp = tempnam(sys_get_temp_dir(), 'thumb');
file_put_contents($tmp, $bytes);
try {
    $thumb = new \PHPThumb\Imagick($tmp);
    // ... do work ...
} finally {
    @unlink($tmp);
}
```

See [[Getting Started#loading-from-a-binary-string|Getting Started]] for the recommended pattern.

### `image_filter.php`

`PHPThumb\GD::imageFilter()` accepts the `IMG_FILTER_*` constants from GD's `imagefilter()` (colorize, grayscale, blur, etc.). `PHPThumb\Imagick::imageFilter()` wraps `Imagick::filter()`, which takes a *different* constant family — `Imagick::FILTER_*`, the resize-style convolution kernels (Catmull-Rom, Lanczos, Gaussian, etc.). The two constant families have no meaningful overlap, so `IMG_FILTER_COLORIZE` cannot be passed through `PHPThumb\Imagick::imageFilter()`.

To achieve the same visual effect on the Imagick backend, call Imagick's native method directly on `getOldImage()`:

```php
$imagick = $thumb->getOldImage();
$color = new \ImagickPixel('rgb(160, 20, 20)');
$imagick->colorizeImage($color, 1.0);
$thumb->setOldImage($imagick);
$thumb->show();
```

A few useful mappings:

| GD constant | Imagick equivalent |
| ----------- | ------------------ |
| `IMG_FILTER_GRAYSCALE`     | `$imagick->setImageColorspace(\Imagick::COLORSPACE_GRAY)` |
| `IMG_FILTER_NEGATE`        | `$imagick->negateImage(false)` |
| `IMG_FILTER_COLORIZE`      | `$imagick->colorizeImage($color, $blend)` |
| `IMG_FILTER_BRIGHTNESS`    | `$imagick->brightnessContrastImage($brightness, 0)` *(Imagick 3.3+)* |
| `IMG_FILTER_CONTRAST`      | `$imagick->brightnessContrastImage(0, $contrast)` *(Imagick 3.3+)* |
| `IMG_FILTER_EDGEDETECT`    | `$imagick->edgeImage($radius)` |
| `IMG_FILTER_EMBOSS`        | `$imagick->embossImage($radius, $sigma)` |
| `IMG_FILTER_GAUSSIAN_BLUR` | `$imagick->gaussianBlurImage($radius, $sigma)` |

The other `IMG_FILTER_*` constants (`MEAN_REMOVAL`, `SMOOTH`, `PIXELATE`, …) have no direct Imagick equivalent.

See [[Imagick API]] for the underlying `imageFilter()` contract.

## URL Caveats

`remote_image_resize.php` demonstrates loading directly from a URL via the constructor argument. Both backends accept URLs, but two gotchas apply:

1. **Use `raw.githubusercontent.com`, not `github.com/<repo>/blob/...`.** The latter returns an HTML page; only the raw form serves the actual asset bytes. The example uses the raw form.
2. **`allow_url_fopen = On`** must be set in `php.ini`. GD uses `getimagesize()` + `imagecreatefrom*()` to fetch; Imagick passes the URL straight to `Imagick::readImage()`, which also respects `allow_url_fopen`.

For repeated fetches in production code, download to disk first and pass the local path — this lets you cache, retry, and avoid hammering the origin.

## Format Lists

`save_differentformat.php` is backend-portable, but the *list* of valid `$format` values differs:

* **GD**: `AVIF`, `GIF`, `JPEG` (or `JPG`), `PNG`, `WEBP`. Argument is case-insensitive — `'png'` and `'PNG'` both work.
* **Imagick**: those plus `BMP`, `HEIC`, `TIFF`, and any other format your local ImageMagick build supports. The argument is passed straight through to ImageMagick, which will throw if it doesn't recognize it.

See [[Installation#format-support-matrix|the format support matrix]] for the full picture, including ImageMagick build dependencies for HEIC and TIFF.

## Notes on Individual Examples

### `watermark.php` — fluent construction

```php
$watermark = new $backend(__DIR__ .'/../tests/resources/test.jpg');

$thumb = new $backend(__DIR__ .'/../tests/resources/test.jpg', [], [
    new PHPThumb\Plugins\Watermark($watermark->resizePercent(20), 'center', 50, 0, 0)
]);
```

The trick here is that `$watermark->resizePercent(20)` returns the same instance (because every manipulation method returns `$this` for chaining). The Watermark constructor accepts `GD|Imagick` as the `$wm` type, so the fluent return value is valid input. The watermark is scaled to 20% of its source before being composited onto the base image.

Note that both `$watermark` and `$thumb` use the same `$backend` — the plugin accepts a mixed pair, but the watermark source has to be a `PHPThumb` instance (not a raw file path or a `\GdImage` / `\Imagick` directly).

### `save_differentformat.php` — relative paths

This example writes to a relative path (`'test.png'`), so it depends on the current working directory being the `examples/` folder. In production code, always pass an absolute path:

```php
$thumb->save('/var/www/thumbnails/test.png', 'png');
```

### `rotate_basic.php`

Rotates 90° CW (or CCW). No special caveats.

### `rotate_advanced.php`

On the GD backend, arbitrary rotations produce black triangles in the corners where the rotated canvas expanded beyond the source. Switch to the Imagick backend if this is unacceptable — `Imagick::rotateImage()` takes an explicit fill color and produces clean corners. See [[Troubleshooting#image-rotation-produces-black-borders|Troubleshooting]] for the full discussion.

## Adding Imagick Variants

The `$backend` switch is the recommended way to try a script on the other backend. If you want to test the same logic on both backends side-by-side without editing each file, a quick approach is to script the substitution:

```bash
# Run all resize_* examples on the Imagick backend
for f in examples/resize_*.php; do
    sed 's/PHPThumb\\GD::class/PHPThumb\\Imagick::class/' "$f" > "/tmp/imagick_$(basename "$f")"
    php "/tmp/imagick_$(basename "$f")" > "/tmp/$(basename "$f" .php).jpg"
done
```

Or, if you want to commit a parallel Imagick variant, just duplicate the file and uncomment the Imagick line. Don't do this for every example though — the `$backend` pattern keeps the repo clean.