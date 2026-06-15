# Plugins — Trim

The Trim plugin automatically removes solid-color borders from the edges of an image. It's useful for scanned documents, photos with white frames, or any image with a uniform background around the content.

## Usage

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use PHPThumb\GD;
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

* Alpha-aware: transparent pixels are not mistaken for the trim color when the trim color is white.
* Throws `\RuntimeException` if the resulting image would be empty (e.g. the entire image matches the trim color).
* Requires the GD implementation of the library.