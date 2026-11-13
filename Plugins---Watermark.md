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
| `$opacity`  | `int`               | `100`          | Watermark opacity, 0–100. Values outside that range are silently clamped.                                   |
| `$offset_x` | `int`               | `0`            | Horizontal offset from the anchored position (negative allowed).                                            |
| `$offset_y` | `int`               | `0`            | Vertical offset from the anchored position (negative allowed).                                              |

The plugin is executed when the image is output — by `show()` or `save()` — so the watermark is composited onto the **already-resized** image.

## How It Works

1. The watermark's current dimensions and pixels are read from the `\PHPThumb` instance you supplied.
2. The anchor keywords are resolved to an `(x, y)` position, and the offsets are added to it.
3. The watermark is composited over the base image at that position.

## Notes

* The watermark source must be wrapped in a PHPThumb instance — you can't pass a raw file path or a `\GdImage` / `\Imagick` directly. Construct a `\PHPThumb\GD` or `\PHPThumb\Imagick` for the watermark image and pass that. The watermark may use a **different backend** from the base image.
* Passing anything else raises a PHP `TypeError` from the `GD|Imagick` union type on the constructor parameter.
* **Position keywords are matched on word boundaries**, so `'bottom right'` and `'bottom-right'`… — well, `'bottom-right'` does *not* match, because the hyphen is not a word boundary. Use a space: `'bottom right'`. Words that are not recognised simply leave that axis centred.
* **The offsets are added to** the anchored position, and may be negative. A large negative offset can push the watermark off the canvas.
* The watermark is composited at its **current size** — it is never scaled to fit. If you resize the watermark instance beforehand, the resized version is used; otherwise pre-scale the file itself.
* On the Imagick backend, opacity is applied via `Imagick::evaluateImage(EVALUATE_MULTIPLY, …, CHANNEL_ALPHA)` rather than the now-removed `setImageOpacity()`. There is **no fallback** to `setImageOpacity()` on older builds.
* The plugin stack runs at most once per instance, so the watermark is never composited twice.

## Backend Differences

| | GD | Imagick |
| --- | --- | --- |
| Applying the watermark | A fresh truecolor canvas is created, the base image is copied onto it, the watermark is composited over that, and the canvas replaces the base image (`setOldImage()`) | The base image is composited **in place** with `Imagick::compositeImage()`; the watermark is cloned first, so the source instance is left untouched |
| Opacity `< 100` | The base region under the watermark is merged with it via `imagecopymerge()` (`imageCopyMergeAlpha()`) | The alpha channel of the cloned watermark is scaled by `opacity / 100` with `evaluateImage()`, then composited with the default (over) operation |
| Opacity `= 100` | A plain `imagecopy()` is used | The same composite is used — only the alpha scaling is skipped |
| Opacity and a watermark **without** an alpha channel | Always applied via the merge path | **Silently ignored** — the alpha scaling is skipped when `getImageAlphaChannel()` reports no alpha, so the watermark is drawn fully opaque |
| Transparency handling | For PNG output the canvas is created with `imagealphablending(false)` and `imagesavealpha(true)` | The watermark's own alpha channel is honoured by the composite |
| Palette sources (GIF) | The result is always truecolor — the base image's palette is not carried over | The base image keeps its palette and is modified in place |