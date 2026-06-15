# Plugins — Watermark

The Watermark plugin overlays an image on top of your working image, with full control over position, opacity, and offset.

## Usage

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use PHPThumb\GD;
use PHPThumb\Plugins\Watermark;

$wm = new GD('watermark.png');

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

| Parameter   | Type     | Default        | Description                                                                                                |
| ----------- | -------- | -------------- | ---------------------------------------------------------------------------------------------------------- |
| `$wm`       | `GD`     | _required_     | The watermark source, as a `PHPThumb\GD` instance.                                                         |
| `$position` | `string` | `'center'`     | Anchor keywords. Combine horizontal + vertical: `left`/`west`, `right`/`east`, `top`/`north`/`upper`, `bottom`/`south`/`lower`, or omit one axis to center. |
| `$opacity`  | `int`    | `100`          | Watermark opacity, 0–100.                                                                                  |
| `$offset_x` | `int`    | `0`            | Horizontal offset from the anchored position (negative allowed).                                            |
| `$offset_y` | `int`    | `0`            | Vertical offset from the anchored position (negative allowed).                                              |

## Notes

* Alpha blending is used when `$opacity < 100`; full opaque watermarks use plain `imagecopy()`.
* The watermark image is not resized — pre-scale it if you need it sized relative to the destination.
* Requires the GD implementation of the library.