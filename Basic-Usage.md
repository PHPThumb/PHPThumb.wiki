# Basic Usage

A quick note before we get started: the image used in these examples is not mine. As far as I know I'm free to use it here. If it's yours and you want credit, or for me to remove it, let me know and I'll take care of it right away.

The original image all these examples use:

![original](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test.jpg)

Every example below shows **both** the GD and Imagick forms. The two are interchangeable; pick whichever backend matches your environment (see [[Backends]] for guidance).

## Showing vs Saving

After manipulating an image, you can either output it directly to the browser with `show()` or write it to disk with `save()`.

When calling `show()`, PHP Thumb sends a `Content-Type` header before the image data. This means you **cannot** show an image in the middle of a normal HTML page — output will have already started by the time the header is sent. (Same restriction as `session_start()` or `setcookie()`.) The standard workaround is a dedicated script — see [SHOWING IMAGES](#Showing-Images) below.

When saving, make sure the target directory is writable by the web server, and prefer absolute paths over relative ones.

Both `show()` and `save()` apply the configured encoder quality for the output format — see [Output Quality](#output-quality) below.

## Resizing

There are three primary ways to resize an image with the library.

### Basic Resizing

Create a thumbnail that fits inside a 100×100 pixel box:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

try {
    // GD backend
    $thumb = new \PHPThumb\GD('/path/to/image.jpg');
    // Imagick backend
    // $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');
} catch (\Exception $e) {
    // handle error here however you'd like
}

$thumb->resize(100, 100);
$thumb->show();
```

Result:

![resize 100x100](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-100x100.jpg)

The actual output is 100×75 px. `resize()` uses a best-fit algorithm: it ensures neither the width nor the height exceeds the values you provided. Passing `0` for either dimension leaves it unconstrained.

### Resize by Percentage

Scale uniformly by a percentage:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
// or: $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');

$thumb->resizePercent(50);
$thumb->show();
```

Result:

![resize 50%](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-50-percent.jpg)

### Adaptive Resizing

When you need uniformly-sized thumbnails regardless of source aspect ratio, use `adaptiveResize()`. It resizes the image to cover the target box, then crops the overflow from the center:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
// or: $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');

$thumb->adaptiveResize(175, 175);
$thumb->show();
```

Result:

![adaptive 175x175](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-175x175-adaptive.jpg)

For finer control over where the crop happens, see [`adaptiveResizePercent()`](./GD-API#adaptiveResizePercent) (or the Imagick equivalent on [[Imagick API]]).

## Cropping

Two built-in crop methods: from the center of the image, or from explicit coordinates (handy with JavaScript croppers).

### Crop From Center

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
// or: $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');

$thumb->cropFromCenter(200, 100);
$thumb->show();
```

Result:

![crop from center 200x100](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-cropfromcenter.jpg)

Omit the second argument to produce a square crop:

```php
$thumb->cropFromCenter(200);
```

Result:

![crop from center square 200x200](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-cropfromcenter-square.jpg)

### Vanilla Cropping

Provide starting x/y coordinates plus width and height:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
// or: $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');

$thumb->crop(100, 100, 300, 200);
$thumb->show();
```

Result:

![crop 300x200 from (100,100)](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-crop.jpg)

All crop methods clamp gracefully: if your coordinates or dimensions extend past the source image, the library adjusts them to stay within bounds.

## Rotating Images

> Some GD builds don't include `imagerotate()` (notably the system GD on some Linux distributions). If rotation isn't available on the GD backend, an exception is thrown. The Imagick backend does not have this limitation.

### 90 Degree Rotations

The quickest way to rotate an image:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
// or: $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');

$thumb->rotateImage('CW');   // or 'CCW'
$thumb->show();
```

Result:

![rotate 90 CW](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-rotate-cw.jpg)

### Arbitrary Rotations

For any other angle:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
// or: $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');

$thumb->rotateImageNDegrees(180);
$thumb->show();
```

Result:

![rotate 180](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/test-rotate-180.jpg)

If you're on the GD backend and getting black triangles in the corners of your rotated image, switching to the Imagick backend is the cleanest fix — see [[Troubleshooting#image-rotation-produces-black-borders]].

## Auto-Orienting Phone Photos

Phone cameras often store images in their sensor's natural orientation and embed an EXIF tag indicating the rotation. Without correction, these appear sideways on the web. `autoOrient()` reads the tag and rotates/mirrors the image to match:

```php
$thumb = new \PHPThumb\GD('/path/to/phone-photo.jpg');
$thumb->autoOrient()->resize(800, 0)->show();
```

The method is a no-op when no orientation tag is present (e.g. PNG, AVIF, or images that have already been oriented). It runs gracefully whether or not `ext-exif` is loaded on the GD backend; on the Imagick backend the rotation is handled natively.

## Adding Borders and Text

For a quick "framed caption" effect:

```php
$thumb = new \PHPThumb\GD('/path/to/photo.jpg');
$thumb->resize(800, 0)
      ->sharpen()
      ->border(4, '#000000')
      ->text('© PHPThumb', 'bottom-right', [
          'size'  => 14,
          'color' => '#FFFFFF',
          'shadow' => ['enabled' => true],
      ])
      ->show();
```

On systems with [fontconfig](https://www.freedesktop.org/wiki/Software/fontconfig/) installed (most Linux distributions, macOS, and BSDs), the backend automatically resolves a usable TTF font via `fc-match`. You don't need to provide a `'font'` path — pass the option only when you want a specific font. On systems without fontconfig, `text()` falls back to a scan of well-known system font paths (`/usr/share/fonts/dejavu/`, `/Library/Fonts/Arial.ttf`, `C:\Windows\Fonts\arial.ttf`, etc.); if none of those exist either, GD falls back to its built-in font, which ignores `size`, `angle`, `shadow`, and `stroke`.

For full control over the text rendering — fonts, multi-line alignment with `align`/`lineHeight`, shadow direction, stroke width, background pills — see the [[GD API#text-overlay|text overlay section in the GD API reference]].

For cross-backend parity notes (GD vs Imagick rotation direction, font size conventions, known size differences), see [[Backends]].

## Rounding the Corners

`roundedCorners()` cuts the four corners with an anti-aliased arc. The image dimensions do not change:

```php
$thumb = new \PHPThumb\GD('/path/to/photo.png');
$thumb->resize(800, 0)
      ->roundedCorners(30)                 // transparent corners
      ->show();
```

The corners are transparent by default, so use a PNG, WebP or AVIF source. For a JPEG output — which has no alpha channel — pass a fill colour instead:

```php
$thumb = new \PHPThumb\GD('/path/to/photo.jpg');
$thumb->resize(800, 0)
      ->roundedCorners(30, '#FFFFFF')      // opaque white corners
      ->save('rounded.jpg', 'JPEG');
```

See [[GD API#rounded-corners]] and [[Imagick API#rounded-corners]] for the full details, including the per-format behaviour differences.

## Vignetting the Edges

The `Vignette` plugin darkens the edges of the image with a soft, analytic falloff — the classic photographic vignette. It is a plugin, so it is passed to the constructor:

```php
use PHPThumb\Plugins\Vignette;

$thumb = new \PHPThumb\GD('/path/to/photo.jpg', [], [
    new Vignette(
        amount: 60,            // 0-100: how dark the corners get
        radius: 50,            // 0-100: the size of the untouched centre
        color:  '#000000'      // the colour the edges fade toward
    )
]);

$thumb->resize(800, 0)->show();
```

Two things are worth knowing:

* The `radius` is a **percentage of the half-width and half-height of the image**, not a number of pixels — so the same setting gives the same look on every image. `radius: 0` starts the falloff at the centre, `radius: 100` darkens only the four corners.
* The plugin runs when the image is written, so the falloff is calculated from the dimensions of the **output** — the vignette always fits the frame.

The alpha channel is never touched, so a transparent PNG keeps its transparency and can be combined with `roundedCorners()`. Both backends produce exactly the same pixels.

See [[Plugins - Vignette]] for the full details.

## Output Quality

Every format has its own quality option, and they're applied by both `show()` and `save()`:

| Option | Backend | Default | Controls |
|--------|---------|---------|----------|
| `jpegQuality` | GD & Imagick | `100` | JPEG output quality |
| `jxlQuality` | Imagick | `90` | JPEG XL output quality |
| `webpQuality` | GD & Imagick | `100` | WebP output quality |
| `avifQuality` | GD & Imagick | `100` | AVIF output quality |

```php
$thumb = new \PHPThumb\GD('/path/to/image.jpg', [
    'jpegQuality' => 85,
    'webpQuality' => 85,
]);
```

The 0–100 scale is **not** interchangeable between codecs — each maps it onto a different internal parameter (libjpeg quantization tables, libwebp VBR quality, an AV1 quantizer, libjxl `distance`). `quality 80` in JPEG and `quality 80` in JXL are two different things that merely share an integer. That's why `jxlQuality` is a separate option and deliberately does **not** fall back to `jpegQuality`.

Passing `null` for any quality option means "apply no quality setting" and leaves the codec's own default in place — it is **not** the same as a quality of `0`.

### Quality presets

For a one-call solution that produces a comparable *perceptual* result across formats, use a preset:

```php
$thumb = new \PHPThumb\GD('/path/to/image.jpg');
$thumb->setQualityPreset('medium')
      ->resize(800, 0)
      ->save('/path/to/image.webp', 'WEBP');
```

Or as a constructor option:

```php
$thumb = new \PHPThumb\GD('/path/to/image.jpg', [
    'qualityPreset' => 'medium',
]);
```

| Preset | jpeg | webp | avif | jxl | Meaning |
|--------|------|------|------|-----|---------|
| `off` | `null` | `null` | `null` | `null` | No quality applied; each codec's own default |
| `max` | 100 | 100 | 100 | 100 | Maximum quality each codec offers |
| `high` | 90 | 88 | 65 | 90 | Visually near-lossless |
| `medium` | 80 | 78 | 50 | 78 | Good quality; typical for web delivery |
| `low` | 65 | 62 | 35 | 62 | Aggressive compression; small files |

Notes:

- The top tier is named **`max`**, not `lossless` — JPEG and WebP remain lossy at their maximum quality; only AVIF and JXL can reach true lossless.
- The preset is expanded **before** your own options, so an explicit per-format value always wins:

  ```php
  $thumb = new \PHPThumb\Imagick('photo.jpg', [
      'qualityPreset' => 'low',
      'jpegQuality'   => 92,   // overrides the preset for JPEG only
  ]);
  ```

- GD has no JPEG XL codec, so presets leave `jxlQuality` untouched on the GD backend.

See [[Configuration]] for the full option reference and [[Quality Presets]] for the per-codec tuning details.

## Saving Images

Pass the full absolute path to `save()`:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

$thumb = new \PHPThumb\GD('/path/to/image.jpg');
// or: $thumb = new \PHPThumb\Imagick('/path/to/image.jpg');

// ... do your manipulations ...
$thumb->save('/path/to/new_image.jpg');
```

You can also convert to a different format by passing it as the second argument:

```php
$thumb->save('/path/to/new_image.png', 'PNG');
```

Valid formats depend on your backend:

* **GD**: `AVIF`, `GIF`, `JPEG` (or `JPG`), `PNG`, `WEBP`
* **Imagick**: the formats listed above plus `BMP`, `HEIC`, `JXL`, `TIFF`, and any other format your local ImageMagick build supports. The GD `save()` validates against a fixed list; Imagick passes the format through to ImageMagick, which will throw if it doesn't recognize it.

> **Heads up:** Converting from an alpha-capable format (PNG, WEBP) to one that doesn't support transparency (JPEG) may produce odd black matting. Flatten or pad onto a solid background first if that's an issue.

### JPEG XL output (Imagick only)

JPEG XL is the successor to JPEG and is supported on the Imagick backend. It has its own quality option, because its encoder parameter is not interchangeable with JPEG's:

```php
$thumb = new \PHPThumb\Imagick('/path/to/image.jpg', [
    'jxlQuality' => 90,
]);

$thumb->resize(1200, 0)->save('/path/to/image.jxl', 'JXL');
```

Or use a preset, which picks a per-codec value producing a comparable perceptual result:

```php
(new \PHPThumb\Imagick('/path/to/image.jpg'))
    ->setQualityPreset('high')
    ->save('/path/to/image.jxl', 'JXL');
```

## Showing Images

Because `show()` sends a header, you can't simply call it mid-page. The common pattern is a dedicated script that streams a single image:

```php
<?php
// show_image.php
require_once __DIR__ . '/vendor/autoload.php';

$fileName = isset($_GET['file']) ? urldecode($_GET['file']) : null;

if ($fileName === null || !file_exists($fileName)) {
    // serve a default image, send a 404, whatever you like
    http_response_code(404);
    exit;
}

try {
    $thumb = new \PHPThumb\GD($fileName);
    // or: $thumb = new \PHPThumb\Imagick($fileName);
} catch (\Exception $e) {
    http_response_code(500);
    exit;
}

$thumb->adaptiveResize(80, 80);
$thumb->show();
```

Reference it from your HTML with a regular `<img>` tag:

```html
<img src="show_image.php?file=<?php echo urlencode('/path/to/image.jpg'); ?>" />
```

This works fine for a handful of images but can put noticeable load on your server for large galleries — consider caching generated thumbnails to disk.

## Chaining Functions

Every manipulation method returns `$this`, so you can chain operations on a single instance. Without chaining:

```php
$thumb = new \PHPThumb\GD('/path/to/image.jpg');
$thumb->resize(150, 200);
$thumb->cropFromCenter(100);
$thumb->show();
```

With chaining:

```php
$thumb = new \PHPThumb\GD('/path/to/image.jpg');
$thumb->resize(150, 200)->cropFromCenter(100)->show();
```

Much tidier. The same chain works on `\PHPThumb\Imagick`.