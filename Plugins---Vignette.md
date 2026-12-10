# Plugins — Vignette

The Vignette plugin darkens the edges of an image with a soft, analytic falloff — the classic photographic vignette. The centre of the frame is left untouched, and the periphery is blended toward a colour of your choosing.

Works with both `\PHPThumb\GD` and `\PHPThumb\Imagick` backends, and produces **exactly the same pixels** on both.

## Usage

```php
<?php
require_once __DIR__ . '/vendor/autoload.php';

use PHPThumb\GD;        // or: use PHPThumb\Imagick;
use PHPThumb\Plugins\Vignette;

$thumb = new GD('photo.jpg', [], [
    new Vignette(
        amount: 60,            // 0-100: how dark the corners get
        radius: 50,            // 0-100: the size of the untouched centre
        color:  '#000000',     // the colour the edges fade toward
        shape:  'ellipse'      // 'ellipse' follows the frame, 'circle' does not
    )
]);

$thumb->resize(800, 0)->show();
```

### Constructor Parameters

| Parameter | Type              | Default        | Description |
| --------- | ----------------- | -------------- | ----------- |
| `$amount` | `int`             | `60`           | How strongly the corners are darkened, 0–100. `0` is a no-op. `100` blends the corners all the way to the target colour. |
| `$radius` | `int`             | `50`           | The radius of the untouched centre, 0–100. It is a **percentage of the half-width and half-height of the image**, not a number of pixels. |
| `$color`  | `string\|array`   | `'#000000'`    | The colour the periphery fades toward. A hex string (`#000000`, `000`, `0x000000`) or an `[r, g, b]` array. |
| `$shape`  | `string`          | `'ellipse'`    | `ellipse` follows the frame of the image, `circle` keeps the falloff circular and centred on the image. |

Values outside the documented ranges raise an `\InvalidArgumentException`, as does an unknown `$shape` or an unparseable `$color`.

The plugin is executed when the image is output — by `show()`, `save()` or `getImageAsString()` — so the vignette is applied to the **already-resized** image.

## How It Works

The falloff is evaluated analytically for every pixel, from the distance between the pixel's centre and the centre of the image:

1. The pixel is projected onto normalised coordinates, where `0` is the centre of the image, `1` is the middle of an edge and `√2` is a corner.
2. The distance is mapped onto the configured `$radius` and the full strength at the corners.
3. A **smoothstep** curve is applied, so the transition has no visible edge where it starts and no visible edge where it saturates.
4. The colour channels are blended toward `$color` by that strength.

There is no supersampling and no blur pass, so the result is smooth by construction rather than by approximation.

### The radius is a percentage, not a number of pixels

| `$radius` | Effect |
| --------- | ------ |
| `0` | The falloff starts at the centre — the whole image is graded, the corners the most. |
| `50` | The middle half of the frame stays untouched. |
| `100` | Only the four corners are darkened; the edge midpoints are left alone. |

Because it is relative to the frame, the same `$radius` produces the same *look* on every image — which is usually what you want for a gallery of thumbnails.

## Notes

* **The alpha channel is never touched.** The vignette only blends the colour channels, so a transparent PNG keeps its transparency — including the corners cut by [[GD API#rounded-corners|`roundedCorners()`]]. Fully transparent pixels are skipped altogether, leaving the colour underneath them intact.
* **The plugin runs at output time**, so the falloff is calculated from the dimensions of the image that is actually written. A vignette therefore always fits the frame, whatever the source was scaled to.
* **Both backends produce identical pixels.** They run the same arithmetic on 8-bit values, which is asserted by a cross-backend test that compares every pixel of the two outputs.
* **A palette source is promoted to true colour** on GD, because a palette image cannot be read pixel by pixel as ARGB. The result is a true-colour image, which GD re-quantises when writing GIF output.
* The plugin stack runs at most once per instance, so the vignette is never applied twice.

## Backend Differences

| | GD | Imagick |
| --- | --- | --- |
| Applying the effect | The working image is modified **in place**: the pixels are read with `imagecolorat()` and written back with `imagesetpixel()` | The working image is modified **in place**: the pixels are read with `exportImagePixels()` and written back with `importImagePixels()` |
| Pixel exchange | 8-bit ARGB, written directly | 8-bit `RGB` or `RGBA`, exported and imported as `PIXEL_CHAR` |
| Alpha channel | The alpha byte is read and written back unchanged; alpha blending is switched off for the write pass so that `imagesetpixel()` stores the value verbatim | The alpha bytes are left untouched in the exported array |
| Bit depth | Always 8-bit | Always 8-bit — a 16-bit source is reduced to 8-bit precision when a vignette is applied, because ext-imagick cannot import `PIXEL_SHORT` reliably |
| Palette sources (GIF) | Promoted to true colour first | Modified in place, keeping its palette |
| Output | **Identical to Imagick** | **Identical to GD** |

> The only difference between the two backends is how the pixels are moved around. The falloff itself, and therefore the result, is the same — including for images with partial transparency.
