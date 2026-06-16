# Plugins — Watermark

The Watermark plugin overlays an image on top of your working image, with full control over position, opacity, and offset.

Works with both `\PHPThumb\GD` and `\PHPThumb\Imagick` backends.

## Usage

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use PHPThumb\GD;        // or: use PHPThumb\Imagick;
use PHPThumb\Plugins\Watermark;

$wm = new GD('watermark.png');
// The watermark source must itself be a PHPThumb instance — either
// \PHPThumb\GD or \PHPThumb\Imagick, regardless of which backend the
// base image uses.

$thumb = new GD('photo.jpg', [], [
    new Watermark(
        wm:        $wm,
        position:  'bottom right',
        opacity:   75,    // 0 = invisible, 100 = fully opaque
        offset_x:  10,    // nudge right
        offset_y:  10     // nudge down
    )
]);

$thumb->resize(800, 0)->show();
```

### Constructor Parameters

| Parameter   | Type                | Default        | Description                                                                                                |
| ----------- | ------------------- | -------------- | ---------------------------------------------------------------------------------------------------------- |
| `$wm`       | `GD\|Imagick`       | _required_     | The watermark source, as a `\PHPThumb\GD` or `\PHPThumb\Imagick` instance.                                 |
| `$position` | `string`            | `'center'`     | Anchor keywords. Combine horizontal + vertical: `left`/`west`, `right`/`east`, `top`/`north`/`upper`, `bottom`/`south`/`lower`, or omit one axis to center. |
| `$opacity`  | `int`               | `100`          | Watermark opacity, 0–100.                                                                                  |
| `$offset_x` | `int`               | `0`            | Horizontal offset from the anchored position (negative allowed).                                            |
| `$offset_y` | `int`               | `0`            | Vertical offset from the anchored position (negative allowed).                                              |

## Notes

* The watermark source must be wrapped in a PHPThumb instance — you can't pass a raw file path or a `\GdImage` / `\Imagick` directly. Construct a `\PHPThumb\GD` or `\PHPThumb\Imagick` for the watermark image and pass that.
* Alpha blending is used when `$opacity < 100`; full opaque watermarks use plain `imagecopy()` on the GD backend and `Imagick::compositeImage()` on the Imagick backend.
* The watermark image is not resized — pre-scale it if you need it sized relative to the destination.
* On the Imagick backend, opacity is applied via `Imagick::evaluateImage(EVALUATE_MULTIPLY, …, CHANNEL_ALPHA)` rather than the now-removed `setImageOpacity()`. This works on PECL Imagick 3.8.0+; older versions use `setImageOpacity()` internally and behave the same way.