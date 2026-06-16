# Plugins

This section covers the bundled plugins and how to develop your own.

Plugins work on **both** backends — they dispatch internally based on the active `\PHPThumb\GD` or `\PHPThumb\Imagick` instance.

## Bundled Plugins

* [[Plugins - Reflection|Plugins - Reflection]] — glossy reflection effect
* [[Plugins - Trim|Plugins - Trim]] — auto-trim borders of a given color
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

The same registration syntax works with `\PHPThumb\Imagick`. Plugins are invoked automatically in registration order right before `show()` or `save()` is called.

The watermark source can be a `\PHPThumb\GD` or `\PHPThumb\Imagick` instance regardless of which backend you're using for the base image.

## Writing Your Own

See [[Plugin Development]] for a walkthrough of how to build a custom plugin.