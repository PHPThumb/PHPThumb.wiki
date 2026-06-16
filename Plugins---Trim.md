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
| `$sides`  | `string` | `'TBLR'`           | Which sides to trim. Any combination of `T` (top), `B` (bottom), `L` (left), `R` (right).                |

## Notes

* RGB-only comparison: alpha is not considered when matching pixels. Fully-transparent pixels in the trim color are not specially cased, but they also carry no visual content so the trim result is unaffected.
* Throws `\RuntimeException` if the resulting image would be empty (e.g. the entire image matches the trim color).
* On the Imagick backend the plugin uses `Imagick::getPixelRegionIterator()` for row/column scans; on the GD backend it uses direct pixel access.