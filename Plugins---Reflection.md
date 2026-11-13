# Plugins — Reflection

The Reflection plugin generates a glossy, Apple-style reflection under the image. Works with both `\PHPThumb\GD` and `\PHPThumb\Imagick` backends.

## Usage

Pass a configured `Reflection` instance to the constructor along with your image:

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use PHPThumb\GD;        // or: use PHPThumb\Imagick;
use PHPThumb\Plugins\Reflection;

$thumb = new GD('logo.png', [], [
    new Reflection(
        percent:       50,            // % of the source height skipped above the mirrored slice
        reflection:    50,            // reflection height as a % of source height
        white:         80,            // white veil over the reflection (0–100)
        border:        true,          // draw a border and a separator line
        border_color:  '#FFFFFF'      // colour of the border / separator
    )
]);

$thumb->adaptiveResize(250, 250)->show();
```

The plugin is executed when the image is output — by `show()` or `save()` — so the reflection is applied to the **already-resized** image. In the example above the source is cropped to 250×250 first, and the reflection is then added underneath that, producing a 250×375 image.

### Constructor Parameters

| Parameter       | Type     | Default     | Description |
| --------------- | -------- | ----------- | ----------- |
| `$percent`      | `int`    | `50`        | Which part of the source is reflected. The mirrored slice starts `percent`% of the way down the source, so the **bottom `100 − percent`%** of the image is reflected. `0` reflects the whole image; `100` reflects nothing. |
| `$reflection`   | `int`    | `50`        | Height of the reflection as a percentage of the source image height. The result is `height + (height × reflection / 100)` pixels tall. |
| `$white`        | `int`    | `80`        | Strength of the white veil over the reflection (0–100). Higher values hide the reflection more. GD ramps the veil from opaque white at the top of the reflection area to `white`/127 transparency at the bottom; Imagick applies a flat veil of `white`% opacity across the whole reflection area. |
| `$border`       | `bool`   | `false`     | Whether to draw a 1px border. On GD the border encloses the image and its bottom edge doubles as the separator; on Imagick the border encloses the whole canvas and a separate separator line is drawn at the seam. |
| `$border_color` | `string` | `'#FFFFFF'` | Colour of the border and separator. On GD, a hex string (`#RGB` or `#RRGGBB`, with or without the leading `#`; a `&H` prefix is also accepted). On Imagick, any string `ImagickPixel` understands — e.g. `#a4a4a4`, `white`, `rgba(0,0,0,0.5)`. |

## How It Works

1. A slice of the source is copied out, starting `percent`% of the way down the image and running to the bottom edge, then scaled to the requested reflection height.
2. The slice is flipped vertically and composited directly beneath the original image.
3. A white veil is painted over the reflection area.
4. If `$border` is enabled, the border and separator lines are drawn on top.

Because the slice is mirrored, the **bottom edge of the source appears immediately below the source image**, exactly as with a physical reflection.

## Backend Differences

| | GD | Imagick |
| --- | --- | --- |
| Slice source | `imagecopyresampled()` straight from the live image | `cropImage()` on a clone, then `thumbnailImage()` |
| Mirror | `imageflip()` when available, otherwise a row-copy fallback | `rotateImage(180)` + `flopImage()` |
| Canvas | A new truecolor image filled with opaque white | A new `\Imagick` canvas filled with opaque white, with the alpha channel activated (`setImageAlphaChannel()`, falling back to the legacy `setImageMatte()` on ext-imagick 3.4.x) |
| White veil | A **per-row ramp**: fully opaque white on the first row of the reflection area, ramping to `white`/127 transparency on the last row | A **flat** overlay of `white`% opacity over the entire reflection area |
| Border | A rectangle around the **image only** — top, bottom, left and right; the bottom edge doubles as the separator. There is no line along the bottom of the reflection | A rectangle around the **whole canvas** — image *and* reflection — **plus** a separator line at the image/reflection boundary |
| Border colour | `imagecolorallocate()` — always opaque | `ImagickPixel` — may carry alpha |
| PNG alpha | The `alphaMaskColor` option is re-applied as a flood fill over the working image, and `imagesavealpha()` is enabled | The source and the mirrored slice are composited onto an opaque white canvas |

> The two backends do not produce identical output: the GD veil is a vertical ramp while the Imagick veil is uniform, and the border covers a different area on each.

## Notes

* The plugin is executed at output time (by `show()` or `save()`), after any resize or crop has been applied.
* `execute()` dispatches on the backend: `Imagick` instances take the Imagick path, everything else takes the GD path, which calls GD's image functions directly.
* GD's `imageflip()` fallback (for GD builds without it) copies the image row by row — slower, but the result is the same.
* **Keep `$reflection` at `1` or above.** A value that rounds to `0` produces a zero-height reflection area and the GD branch raises an error when it copies the slice. The Imagick branch clamps the height to a minimum of 1px instead.
* **Keep `$percent` below `100`.** At `100` there is no source region left to mirror; the GD branch raises an error, and the Imagick branch ends up with a degenerate 1px slice.