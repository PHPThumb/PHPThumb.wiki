# Plugins — Trim

The Trim plugin automatically removes solid-color borders from the edges of an image. It's useful for scanned documents, photos with white frames, or any image with a uniform background around the content.

Works with both `\PHPThumb\GD` and `\PHPThumb\Imagick` backends.

## Usage

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use PHPThumb\GD;        // or: use PHPThumb\Imagick;
use PHPThumb\Plugins\Trim;

$thumb = new GD('scan.jpg', [], [
    new Trim(
        color: [255, 255, 255],   // RGB white — the border color to detect
        sides: 'TBLR'             // trim Top, Bottom, Left, and Right
    )
]);

$thumb->show();
```

### Constructor Parameters

| Parameter | Type     | Default            | Description                                                                                              |
| --------- | -------- | ------------------ | -------------------------------------------------------------------------------------------------------- |
| `$color`  | `array`  | `[255, 255, 255]`  | RGB color to trim, as a 3-element array of integers (0–255).                                             |
| `$sides`  | `string` | `'TBLR'`           | Which sides to trim. Any combination of `T` (top), `B` (bottom), `L` (left), `R` (right), 1–4 characters. |

Invalid values are rejected at construction time with an `\InvalidArgumentException`:

* `$color` must have exactly three elements, each numeric and in the range 0–255.
* `$sides` must be 1–4 characters, each one of `T`, `B`, `L` or `R`. (Repeated letters are accepted but have no effect.)

The plugin is executed when the image is output — by `show()` or `save()` — so it trims the **already-resized** image.

## How It Works

Each requested side is measured independently by walking inward from that edge until a row or column is found that contains a pixel which does **not** match the trim colour. The four measurements are then used to crop the image to the content bounding box.

## Notes

* **Exact match only.** A pixel matches only when its red, green and blue values are exactly equal to the trim colour — there is no tolerance. An off-white border, a JPEG compression artefact or an anti-aliased edge will not be trimmed unless the colour matches exactly.
* **The sides are measured independently** against the original image, so a border wider than the content can produce an empty result. Throws a `\RuntimeException` in that case (e.g. the entire image matches the trim colour).
* **Alpha handling differs between the backends** — see the table below.
* On the Imagick backend the plugin uses `Imagick::getPixelRegionIterator()` for row/column scans; on the GD backend it uses `imagecolorat()` direct pixel access.
* The plugin stack runs at most once per instance, so trimming is never applied twice to the same image.

## Backend Differences

| | GD | Imagick |
| --- | --- | --- |
| Pixel read | `imagecolorat()` per pixel — truecolor images are decoded straight from the ARGB value, palette images are looked up via `imagecolorsforindex()` | `Imagick::getPixelRegionIterator()` — one region per row / column |
| Alpha in the match | A fully transparent pixel (GD alpha `127`) **always counts as a match**, whatever its RGB value, because it carries no visual content | Alpha is never read; the match is on the RGB values only. A fully transparent pixel whose RGB is *not* the trim colour therefore counts as **content** and stops the trim on that side |
| Applying the trim | The trimmed region is copied into a fresh image | The image is cropped in place with `cropImage()`, and the page is reset with `setImagePage()` |
| Palette sources (GIF) | The palette is copied to the new image, and the transparent colour index is preserved when the `preserveTransparency` option is enabled | Untouched — the crop is in place |
| Alpha sources (PNG) | The new image gets `imagealphablending(false)` and `imagesavealpha(true)` when the format is PNG and the `preserveAlpha` option is enabled | Untouched — the crop is in place |

