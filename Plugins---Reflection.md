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
        percent:       50,            // % of source to include in the reflection
        reflection:    50,            // reflection height as a % of source height
        white:         80,            // fade-to-white intensity (0–100)
        border:        true,          // draw a separator line between image and reflection
        border_color:  '#FFFFFF'      // hex color of the separator
    )
]);

$thumb->adaptiveResize(250, 250)->show();
```

### Constructor Parameters

| Parameter      | Type      | Default      | Description                                                                          |
| -------------- | --------- | ------------ | ------------------------------------------------------------------------------------ |
| `$percent`     | `int`     | `50`         | What portion of the source image to reflect (1–100).                                 |
| `$reflection`  | `int`     | `50`         | Reflection height as a percentage of the source image height (1–100).                |
| `$white`       | `int`     | `80`         | White transparency applied to the fade gradient (1–100). Higher = stronger fade.     |
| `$border`      | `bool`    | `false`      | Whether to draw a thin border between the image and its reflection.                  |
| `$border_color`| `string`  | `'#FFFFFF'`  | Hex color of the separator border (e.g. `#a4a4a4`).                                  |

## Notes

* Alpha is preserved for PNG sources.
* On the Imagick backend, the fade gradient is rendered as a single composite over the reflection area, matching the visual output of the GD per-row implementation.
* On the GD backend, the plugin uses `imageflip()` when available and falls back to a row-copy implementation on older GD builds.