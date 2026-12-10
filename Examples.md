# Examples

The `examples/` directory contains **32 runnable PHP scripts** that demonstrate each piece of the library. Most work with **both** `\PHPThumb\GD` and `\PHPThumb\Imagick`; two are GD-only for reasons explained in **GD-only examples** below. The 15 examples added in 2.5.0 are flagged with ✨ in the table.

## Running the Examples

All examples assume the project's standard layout (i.e. `vendor/` is at the repo root, `examples/` and `tests/` are siblings). To run one from the command line:

```bash
php examples/resize_basic.php > /tmp/out.jpg
```

Examples that call `show()` write the resulting image to stdout. The save-related ones write to disk. Browser-friendly examples assume you serve the project through a web server with PHP enabled and visit the URL directly.

## The `$backend` Switch

Every portable example picks its backend with a single line near the top:

```php
// Pick your backend: PHPThumb\GD (default) or PHPThumb\Imagick::class.
$backend = PHPThumb\GD::class;
// $backend = PHPThumb\Imagick::class;
```

The rest of the script instantiates `new $backend(...)` instead of hardcoding a class. To try the same example on the other backend, comment out one line and uncomment the other. Both classes share an identical fluent API, so nothing else changes.

See [[Backends]] for guidance on which to pick. Plugins auto-dispatch internally, so a plugin-using example like `reflection.php` or `trim.php` works on either backend without any change beyond the `$backend` switch.

## The Examples

### Cropping

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `crop_basic.php` | Crop from explicit `x, y, width, height` | Either |
| `crop_basic_fromstring.php` | Load raw bytes, manipulate, emit both debug view and a `data:` URI | **GD only** ⚠️ |
| `crop_fromcenter.php` | Center-crop to a fixed `width × height` | Either |
| `crop_pad.php` | Pad onto a colored canvas (`[192, 212, 45]`) | Either |

### Resizing & Rotating

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `resize_basic.php` | Best-fit resize into a fixed box | Either |
| `resize_percentage.php` | Uniform resize by percentage | Either |
| `resize_adaptive.php` | Cover a target box, then crop the overflow from the center | Either |
| `resize_adaptive_quadrant.php` | Adaptive resize anchored to a specific quadrant (T/B/L/R/C) | Either |
| `rotate_basic.php` | Rotate 90° CW or CCW | Either |
| `rotate_advanced.php` | Rotate by an arbitrary number of degrees | Either |

### Format & I/O

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `save_differentformat.php` | Save to a format other than the source (JPEG → PNG) | Either |
| `save_jxl.php` | Write JPEG XL output with its own `jxlQuality` knob | **Imagick only** ⚠️ |
| `remote_image_resize.php` | Load directly from a URL, then resize | Either |
| `image_filter.php` | Built-in image filter (`IMG_FILTER_COLORIZE`) | **GD only** ⚠️ |

### Plugins

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `reflection.php` | Bundled `Reflection` plugin in front of `adaptiveResize()` | Either |
| `trim.php` | Bundled `Trim` plugin (`TBLR` sides) | Either |
| `vignette.php` | Bundled `Vignette` plugin — soft darkening toward the edges | Either |
| `watermark.php` | Bundled `Watermark` plugin, scaled and overlaid | Either |

### Flipping & Mirroring ✨ (new in 2.5.0)

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `flip_horizontal.php` | Mirror left ↔ right | Either |
| `flip_vertical.php` | Mirror top ↔ bottom | Either |
| `flip_both.php` | Mirror on both axes (equivalent to a 180° rotation) | Either |

### Image Corrections & Filters ✨ (new in 2.5.0)

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `sharpen.php` | Resize + sharpen — the canonical thumbnail pipeline | Either |
| `gamma.php` | Brighten with gamma correction (midtones, no clipped highlights) | Either |
| `border.php` | Add a solid-color frame around an image | Either |
| `border_thick.php` | Polaroid-style thick white border around a square crop | Either |
| `rounded_corners.php` | Cut the four corners with an anti-aliased arc — transparent, or filled | Either |
| `auto_orient.php` | Auto-orient a phone photo based on its EXIF tag | Either |
| `advanced_filters.php` | Chain several filter wrappers (grayscale + contrast + blur) | Either |
| `filter_incantations.php` | Each filter wrapper demonstrated in isolation | Either |

### Text & Watermarks ✨ (new in 2.5.0)

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `text_basic.php` | Simple bottom-right caption. Uses fontconfig auto-resolution on systems that have it; falls back to built-in font otherwise. | Either |
| `text_styled.php` | Stylized caption with shadow, stroke, and rotated angle. Center-anchored, large display-style text. | Either |
| `text_multiline.php` | Multi-line caption with per-line `align` (`right`), `lineHeight` option, and a semi-transparent background pill. | Either |
| `text_rotation.php` | Demonstrates cross-backend rotation parity: `'angle' => -15` produces 15° clockwise on both GD and Imagick. | Either |

### Output Quality ✨ (new in 2.5.0)

| File | What it shows | Backend |
| ---- | ------------- | ------- |
| `quality_preset.php` | Apply a named quality preset (`off` / `max` / `high` / `medium` / `low`) that picks a perceptually comparable value per codec | Either |

## GD-only Examples

Two examples are pinned to GD via a forced `$backend = PHPThumb\GD::class;` plus a header comment block explaining why. If you flip them to Imagick without reading the header, you'll get a runtime error.

### `crop_basic_fromstring.php`

This is the canonical "load from a database column / data URI" pattern. The GD backend detects that the input is raw bytes (rather than a file path or URL) and routes to `imagecreatefromstring()`.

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

See [[Getting Started]] for the recommended pattern.

### `image_filter.php`

`PHPThumb\GD::imageFilter()` accepts the `IMG_FILTER_*` constants from GD's `imagefilter()` (colorize, grayscale, blur, etc.). `PHPThumb\Imagick::imageFilter()` takes a **different** constant family — `\PHPThumb\Imagick::FILTER_*`, the historical ImageMagick 6 `MagickFilterTypes` ids (point, edge-detect, emboss, gaussian, laplacian, sobel, prewitt, roberts, octagon, unsharp). The two families are not interchangeable, so `IMG_FILTER_COLORIZE` cannot be passed through `PHPThumb\Imagick::imageFilter()`.

> ⚠️ **The two families overlap numerically — do not mix them.** `IMG_FILTER_COLORIZE` is `4`, and `\PHPThumb\Imagick::FILTER_EMBOSS` is also `4`. Passing a GD constant to the Imagick backend therefore applies a *different filter*, silently. The full collision table is in [[Imagick API]]; the short version is that only `IMG_FILTER_NEGATE` (0) and `IMG_FILTER_BRIGHTNESS` (2) fail loudly, because they map to the rejected `FILTER_UNDEFINED` and `FILTER_CELLULAR` ids. Every other GD constant silently does something else.

To achieve the same visual effect on the Imagick backend, call Imagick's native method directly on `getOldImage()`:

```php
$imagick = $thumb->getOldImage();
$color = new \ImagickPixel('rgb(160, 20, 20)');
$imagick->colorizeImage($color, 1.0);
$thumb->setOldImage($imagick);
$thumb->show();
```

Some useful mappings — though for most of these the library's own chainable wrappers are the better route, since they work identically on both backends:

| GD constant | Portable wrapper | Imagick equivalent |
| ----------- | ---------------- | ------------------ |
| `IMG_FILTER_GRAYSCALE`     | `grayscale()` | `$imagick->modulateImage(100, 0, 100)` |
| `IMG_FILTER_NEGATE`        | — | `$imagick->negateImage(false)` |
| `IMG_FILTER_COLORIZE`      | — | `$imagick->colorizeImage($color, $blend)` |
| `IMG_FILTER_BRIGHTNESS`    | `brightness($level)` | `$imagick->modulateImage(100 + $level, 100, 100)` |
| `IMG_FILTER_CONTRAST`      | `contrast($level)` | `$imagick->contrastImage($level)` |
| `IMG_FILTER_EDGEDETECT`    | `edgeDetect()` | `$imagick->edgeImage(1)` |
| `IMG_FILTER_EMBOSS`        | `emboss()` | `$imagick->embossImage(0, 1)` |
| `IMG_FILTER_GAUSSIAN_BLUR` | `blur($amount)` | `$imagick->gaussianBlurImage(0, $amount)` |

> **Note:** prefer `modulateImage()` over `setImageColorspace(\Imagick::COLORSPACE_GRAY)` for grayscale. The library's `grayscale()` wrapper uses `modulateImage()` deliberately — a true colorspace conversion can produce unexpected results on subsequent `save()` / `show()` calls for some formats.

The other `IMG_FILTER_*` constants (`MEAN_REMOVAL`, `SELECTIVE_BLUR`, `SMOOTH`, `PIXELATE`, …) have no direct Imagick equivalent. Use the chainable wrappers (`grayscale()`, `brightness()`, `contrast()`, `blur()`, `pixelate()`, `edgeDetect()`, `emboss()`, `smooth()`) instead — those work portably on both backends.

See [[Imagick API]] for the underlying `imageFilter()` contract.

## URL Caveats

`remote_image_resize.php` demonstrates loading directly from a URL via the constructor argument. Both backends accept URLs, but two gotchas apply:

1. **Use `raw.githubusercontent.com`, not `github.com/<repo>/blob/...`.** The latter returns an HTML page; only the raw form serves the actual asset bytes. The example uses the raw form.
2. **`allow_url_fopen = On`** must be set in `php.ini`. GD uses `getimagesize()` + `imagecreatefrom*()` to fetch; Imagick passes the URL straight to `Imagick::readImage()`, which also respects `allow_url_fopen`.

For repeated fetches in production code, download to disk first and pass the local path — this lets you cache, retry, and avoid hammering the origin.

## Format Lists

`save_differentformat.php` is backend-portable, but the *list* of valid `$format` values differs:

* **GD**: `AVIF`, `GIF`, `JPEG` (or `JPG`), `PNG`, `WEBP`. Argument is case-insensitive — `'png'` and `'PNG'` both work.
* **Imagick**: those plus `BMP`, `HEIC`, `JXL`, `TIFF`, and any other format your local ImageMagick build supports. The argument is passed straight through to ImageMagick, which will throw if it doesn't recognize it.

See [[Installation]] for the full picture, including ImageMagick build dependencies for HEIC and TIFF.

## Notes on Individual Examples

### `watermark.php` — Fluent Construction

```php
$watermark = new $backend(__DIR__ .'/../tests/resources/test.jpg');

$thumb = new $backend(__DIR__ .'/../tests/resources/test.jpg', [], [
    new PHPThumb\Plugins\Watermark($watermark->resizePercent(20), 'center', 50, 0, 0)
]);
```

The trick here is that `$watermark->resizePercent(20)` returns the same instance (because every manipulation method returns `$this` for chaining). The Watermark constructor accepts `GD|Imagick` as the `$wm` type, so the fluent return value is valid input. The watermark is scaled to 20% of its source before being composited onto the base image.

Note that both `$watermark` and `$thumb` use the same `$backend` — the plugin accepts a mixed pair, but the watermark source has to be a `PHPThumb` instance (not a raw file path or a `\GdImage` / `\Imagick` directly).

> **Plugin execution.** The plugin stack runs automatically on `show()`, `save()` **and** `getImageAsString()` — but **at most once per instance**. Whichever of those you call first applies the plugins; later calls write or stream the already-plugged image. Without that guard a watermark would be composited twice when you both stream and save the same thumbnail.

### `save_differentformat.php` — Relative Paths

This example writes to a relative path (`'test.png'`), so it depends on the current working directory being the `examples/` folder. In production code, always pass an absolute path:

```php
$thumb->save('/var/www/thumbnails/test.png', 'png');
```

### `save_jxl.php` — JPEG XL Output (Imagick only)

JPEG XL is the successor to JPEG, and ImageMagick can encode it. The example is pinned to Imagick because GD has no JXL codec:

```php
$backend = PHPThumb\Imagick::class;

$thumb = new $backend(__DIR__ . '/../tests/resources/test.jpg', [
    'jxlQuality' => 90,
]);

$thumb->resize(1200, 0)->save(__DIR__ . '/../tests/resources/test.jxl', 'JXL');
```

The `jxlQuality` option is deliberately **separate** from `jpegQuality` — the two codecs' quality scales are not interchangeable, and there is no fallback between them. See [[Configuration#quality-options-are-per-format-not-interchangeable]] for the details.

If your ImageMagick build lacks the JXL delegate, the example will throw an `ImagickException` on write; the format is only available when ImageMagick was compiled with `libjxl` support.

### `quality_preset.php` — One-Call Quality Tiers

Quality numbers aren't comparable between codecs, so the library ships with presets that pick per-codec values producing a comparable *perceptual* result:

```php
$backend = PHPThumb\GD::class;

$thumb = new $backend(__DIR__ . '/../tests/resources/test.jpg');
$thumb->setQualityPreset('medium')
      ->resize(800, 0)
      ->save(__DIR__ . '/../tests/resources/test-medium.webp', 'WEBP');
```

| Preset | jpeg | webp | avif | jxl | Meaning |
|--------|------|------|------|-----|---------|
| `off` | `null` | `null` | `null` | `null` | No quality applied; each codec's own default |
| `max` | 100 | 100 | 100 | 100 | Maximum quality each codec offers |
| `high` | 90 | 88 | 65 | 90 | Visually near-lossless |
| `medium` | 80 | 78 | 50 | 78 | Good quality; typical for web delivery |
| `low` | 65 | 62 | 35 | 62 | Aggressive compression; small files |

> **The `jxl` column is Imagick-only.** GD has no JPEG XL codec, so the GD backend never receives a `jxlQuality` option — a preset simply leaves that key unset. The other three columns apply to both backends.

The same thing can be done via the constructor:

```php
$thumb = new $backend(__DIR__ . '/../tests/resources/test.jpg', [
    'qualityPreset' => 'medium',
]);
```

The preset is expanded **before** your own options, so an explicit per-format value always wins:

```php
$thumb = new $backend(__DIR__ . '/../tests/resources/test.jpg', [
    'qualityPreset' => 'low',
    'jpegQuality'   => 92,   // overrides the preset for JPEG only
]);
```

Preset names are matched case-insensitively after trimming (`'MAX'`, `' Max '` both work); an unknown name throws `\InvalidArgumentException`.

### `rotate_basic.php`

Rotates 90° CW (or CCW). No special caveats.

### `rotate_advanced.php`

On the GD backend, arbitrary rotations produce black triangles in the corners where the rotated canvas expanded beyond the source. Switch to the Imagick backend if this is unacceptable — `Imagick::rotateImage()` takes an explicit fill color and produces clean corners. See [[Troubleshooting]] for the full discussion.

### `flip_*.php` — Aliases

Each `flip_*` example accepts three equivalent direction keywords:

| Direction | Aliases |
|---|---|
| Horizontal (default) | `'horizontal'`, `'h'`, `'lr'` |
| Vertical             | `'vertical'`, `'v'`, `'tb'` |
| Both axes            | `'both'`, `'hv'` |

The aliases are convenient in chained pipelines where you want a short, scannable form (`->flip('h')` reads more like English than `->flip('horizontal')`).

### `sharpen.php` — The Thumbnail Pipeline

```php
$thumb->resize(400, 0)->sharpen(60);
```

This is the canonical "make a thumbnail" pipeline: resize down first (cheaper), then sharpen to recover detail lost in the downscale. `sharpen()` takes an integer in `0..100`. A few practical values:

| Amount | Effect |
|---|---|
| 0   | no-op (skipped) |
| 30  | light crisp |
| 50  | default — moderate sharpening |
| 80  | strong — visible halos at hard edges |
| 100 | maximum — visible artifacts |

Values above 80 start producing the kind of halos that look fine on 200×200 thumbnails but ugly on print. Stick to `40–60` for general use.

> **The default comes from the `sharpenAmount` option.** Calling `sharpen()` with no argument uses the configured `sharpenAmount` value (default `50`), so the pipeline's strength can be set per instance:
>
> ```php
> $thumb = new $backend($path, ['sharpenAmount' => 70]);
> $thumb->resize(400, 0)->sharpen();   // sharpens at 70
> ```
>
> An explicit argument always wins over the option, and an amount of `0` remains a no-op. See [[Configuration]].

> **Backend difference:** the two backends sharpen with different algorithms. Imagick uses a Gaussian-style sharpen (`Imagick::sharpenImage()`); GD uses an unsharp-mask style 3×3 convolution. Both preserve flat regions, but the pixel response differs — don't expect byte-identical output at the same amount.

### `gamma.php`

`gamma(1.5)` lifts midtones without clipping highlights as harshly as a flat brightness boost. Realistic adjustment range is `0.5..2.0`:

- `gamma(0.5)` — darken significantly (suitable for over-exposed photos)
- `gamma(1.0)` — no-op
- `gamma(1.5)` — moderate brighten
- `gamma(2.0)` — strong brighten

On the GD backend, this wraps `imagegammacorrect()` (input gamma assumed to be 1.0 / sRGB). On Imagick, it wraps `Imagick::gammaImage()`. The two implementations produce *visually* similar but not pixel-identical results.

### `border.php` and `border_thick.php`

`border()` takes a thickness in pixels and a color (hex string or RGB array). The frame grows the canvas by `2 × thickness` in both axes — the original pixel data is preserved untouched in the center. Use a 2–12 px border for inline images, 40+ for the polaroid effect shown in `border_thick.php`.

The color accepts:

```php
$thumb->border(12, '#000000');    // hex
$thumb->border(12, '#f80');       // shorthand hex
$thumb->border(12, 'FF8800');     // hex without #
$thumb->border(12, [255, 0, 0]);  // RGB array
```

> **Backend difference — PNG transparency.** GD preserves the alpha channel of a PNG source, so transparent regions stay transparent inside the frame. Imagick composites onto an **opaque** canvas, so those regions take the border colour instead. Use a JPEG source if you want identical output on both backends.

### `rounded_corners.php`

`roundedCorners()` cuts the four corners with an anti-aliased quarter-circle arc. The image dimensions do not change — unlike `border()`, which grows the canvas.

```php
$thumb->roundedCorners(30);                  // transparent corners
$thumb->roundedCorners(30, '#FFFFFF');       // opaque white corners
$thumb->roundedCorners(30, [200, 200, 200]); // opaque light-grey corners
```

The arc is anti-aliased analytically, so the edge fades smoothly instead of stair-stepping, and the two backends agree to within one 8-bit alpha step.

The radius is **clamped** to half of the smaller image dimension, so the four corner blocks can never overlap — `roundedCorners(9999)` is a valid call, not an error.

**Which mode to use depends on the output format:**

| Output | Mode | Why |
| ------ | ---- | --- |
| PNG, WebP, AVIF | transparent (default) | The alpha channel carries the rounded shape |
| JPEG | fill | JPEG has no alpha channel — without a fill, GD shows the raw pixels in the cut-out area and Imagick shows black |
| GIF | fill on GD, either on Imagick | GD re-quantises a true-colour image back to a palette and drops the transparency; Imagick carries it through |

### `vignette.php`

The `Vignette` plugin darkens the edges of the image with a soft, analytic falloff.

```php
$thumb = new PHPThumb\GD('photo.jpg', [], [
    new PHPThumb\Plugins\Vignette(
        amount: 60,            // 0-100: how dark the corners get
        radius: 50,            // 0-100: the size of the untouched centre
        color:  '#000000',     // the colour the edges fade toward
        shape:  'ellipse'      // 'ellipse' follows the frame, 'circle' does not
    )
]);

$thumb->resize(400, 0)->show();
```

The falloff is evaluated analytically for every pixel and smoothed with a smoothstep curve, so there is no banding and no visible edge where the gradient starts. **Both backends produce exactly the same pixels** — not merely similar ones.

The `radius` is a **percentage of the half-width and half-height of the image**, not a number of pixels, so the same setting gives the same look on every image. `radius: 0` starts the falloff at the centre, `radius: 100` darkens only the four corners.

The plugin is applied when the image is written, so the falloff is calculated from the dimensions of the **output** — the vignette always fits the frame.

> **The alpha channel is never touched**, so a transparent PNG keeps its transparency and can be combined with `roundedCorners()`. Fully transparent pixels are skipped altogether.

See [[Plugins - Vignette]] for the full details.

### `auto_orient.php`

Wraps the `autoOrient()` method which reads the source's EXIF orientation tag (1–8) and applies the corresponding rotation/flip combination so the result displays "right side up". Common when uploading phone photos.

**Behavior on the two backends:**

- **GD**: only handles JPEG. For PNG, GIF, WEBP, AVIF, HEIC, TIFF — silent no-op. Requires `ext-exif`. The example includes a `tests/resources/exif_orientation.jpg` fixture that demonstrates orientation 6 (90° CW rotation).
- **Imagick**: handles all formats that carry EXIF natively (JPEG, TIFF, HEIC). No-op for formats without orientation metadata. Requires `ext-imagick`.

Both backends are **idempotent** — calling `autoOrient()` twice never rotates twice. (The GD backend records that the orientation has been applied, because the EXIF tag lives in the source file rather than in the in-memory image; Imagick resets the tag to `TOPLEFT` as a side effect of its own `autoOrient()`.)

If neither fixture nor system image has EXIF orientation metadata, the call is silently a no-op — exactly what you want for the 90% of images that don't need re-orientation.

### `advanced_filters.php` vs `filter_incantations.php`

These two examples show the same set of filters (`grayscale()`, `contrast()`, `blur()`, etc.) from different angles:

- `advanced_filters.php` — chains **several** wrappers together into one image (grayscale + contrast + blur + border). Demonstrates that the wrappers are mutually compatible and order-insensitive for most pairs.
- `filter_incantations.php` — applies **each** wrapper to a fresh thumbnail, so you can see them in isolation and pick the right strength for each effect.

Both are useful — start with `filter_incantations.php` to find values you like, then compose them in `advanced_filters.php`.

> **Backend difference:** `brightness()`, `contrast()` and `smooth()` map onto different native operations in each backend, and the magnitude is not calibrated between them — a given `$level` is not equally strong on both. The direction of the effect matches.

### `text_*.php` — Font Resolution

The text examples rely on the backend's built-in font resolution rather than a manual `foreach` loop. On systems with [fontconfig](https://www.freedesktop.org/wiki/Software/fontconfig/) installed (most Linux distributions, macOS, and BSDs), the backends resolve a usable TTF font via `fc-match` automatically — no explicit `'font'` option needed. On systems without fontconfig, the backend scans a curated list of well-known system paths (`/usr/share/fonts/dejavu/`, `/Library/Fonts/Arial.ttf`, `C:\Windows\Fonts\arial.ttf`, etc.) and falls back to the built-in font as a final option.

To force a specific font in any example, add the path explicitly:

```php
'font' => '/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf',
```

On the GD backend, passing a path that doesn't exist emits an `E_USER_WARNING` and falls back to fontconfig (or the built-in font). On Imagick, the same condition falls back silently.

Built-in fonts (the last-resort fallback on both backends) ignore `size`, `angle`, `shadow`, and `stroke`. If your text looks small and unstyled, that's the symptom — install `fonts-dejavu-core` (Debian/Ubuntu), `dejavu-sans-fonts` (Fedora), or `ttf-dejavu` (Arch) to enable TTF rendering.

### `text_multiline.php` — Multi-line Captions

Pass `"\n"` inside the text string to render multiple lines. The backend splits on `"\n"`, measures each line individually, and renders them in sequence:

```php
$thumb->text("PHPThumb library\n© 2.5", 'bottom-right', [
    'size'   => 14,
    'color'  => '#FFFFFF',
    'align'  => 'right',         // per-line: 'left' | 'center' | 'right'
    'lineHeight' => 1.4,        // visual gap multiplier on size
    'background' => [
        'enabled' => true,
        'color'   => '#000000',
        'padding' => 8,
        'alpha'   => 60,
    ],
]);
```

The background pill wraps the **full** multi-line block (not per-line). Per-line alignment is honored — `'align' => 'right'` right-aligns shorter lines within the block's bounding box.

Line spacing is computed from font-level metrics (measured via a `'Hgjpqy0123456789'` probe string) with a 30% buffer and `2 × stroke_w` compensation when stroke is enabled. This guarantees no line overlap regardless of input content, even for strings without descender glyphs like `'PHPThumb 2.5'`.

> **The `lineHeight` default is `1.3` on both backends** when a TTF font is in use. GD falls back to `1.5` only when it has dropped to the built-in bitmap font, where no font metrics are available. The `'lineHeight'` option overrides the per-backend default — set it explicitly when you need cross-backend pixel-identical multi-line output.

### All 2.5.0 Examples — Common Conventions

Every new example in 2.5.0 follows the same conventions as the existing ones:

- `$backend = PHPThumb\GD::class;` near the top, commented-out alternative for Imagick
- Single line of method chaining between `new $backend(...)` and `->show()`
- One specific feature in the foreground, no decorative extras

This makes them easy to diff against each other to see how a single option changes the output.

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
