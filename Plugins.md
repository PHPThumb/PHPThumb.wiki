# Plugins

This section covers the bundled plugins and how to develop your own.

Plugins work on **both** backends — they dispatch internally based on the active `\PHPThumb\GD` or `\PHPThumb\Imagick` instance.

## Bundled Plugins

* [[Plugins - Reflection|Plugins - Reflection]] — glossy reflection effect
* [[Plugins - Trim|Plugins - Trim]] — auto-trim borders of a given color
* [[Plugins - Vignette|Plugins - Vignette]] — soft darkening toward the edges of the image
* [[Plugins - Watermark|Plugins - Watermark]] — overlay an image watermark

## Registering a Plugin

Plugins are passed as the third constructor argument:

```php
<?php
use PHPThumb\GD;
use PHPThumb\Plugins\Watermark;

$wm   = new GD('watermark.png');
// The watermark source must itself be a PHPThumb instance. On the
// Imagick backend you can pass a PHPThumb\Imagick here:
$thumb = new GD('photo.jpg', [], [
    new Watermark($wm, 'bottom right', opacity: 75)
]);

$thumb->resize(800, 0)->show();
```

The same registration syntax works with `\PHPThumb\Imagick`. Plugins are invoked automatically in registration order right before `show()`, `save()` or `getImageAsString()` is called.

> **The stack runs at most once per instance.** The first output call applies the plugins; any later call reuses the already-plugged image. Without this guard a watermark would be composited twice when you both stream and save the same thumb.

Each bundled plugin takes its own constructor arguments:

```php
new Reflection(percent: 50, reflection: 50, white: 80, border: false, border_color: '#FFFFFF');
new Trim(color: [255, 255, 255], sides: 'TBLR');
new Vignette(amount: 60, radius: 50, color: '#000000', shape: 'ellipse');
new Watermark($wm, 'bottom right', opacity: 75, offset_x: 0, offset_y: 0);
```

The watermark source can be a `\PHPThumb\GD` or `\PHPThumb\Imagick` instance regardless of which backend you're using for the base image.

## When Plugins Run

Plugins are executed **after** all chained manipulations, so they always see the final working image:

```php
$thumb->resize(800, 0)->show();   // the plugin sees the 800px-wide image
```

That means a `Trim` plugin trims the already-resized image, and a `Reflection` plugin adds its reflection underneath the final dimensions.

## Error Handling

* `Trim` validates its arguments in the constructor and throws an `\InvalidArgumentException` for an invalid colour or side string. It throws a `\RuntimeException` at output time if the trim would leave an empty image.
* `Vignette` validates its arguments in the constructor and throws an `\InvalidArgumentException` for an `$amount` or `$radius` outside 0–100, an unknown `$shape`, or an unparseable `$color`.
* `Watermark` clamps `$opacity` to 0–100 and rejects anything that is not a `GD`/`Imagick` instance.
* `Reflection` performs no validation — keep `$reflection` at 1 or above and `$percent` below 100, or the GD branch will fail.

## Writing Your Own

See [[Plugin Development]] for a walkthrough of how to build a custom plugin.