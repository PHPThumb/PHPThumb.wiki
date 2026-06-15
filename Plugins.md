# Plugins

This section covers the bundled plugins and how to develop your own.

## Bundled Plugins

* [[Plugins - GD Reflection|Plugins - GD Reflection]] — glossy reflection effect
* [[Plugins - Trim|Plugins - Trim]] — auto-trim borders of a given color
* [[Plugins - Watermark|Plugins - Watermark]] — overlay an image watermark

## Registering a Plugin

Plugins are passed as the third constructor argument:

```php
<?php
use PHPThumb\GD;
use PHPThumb\Plugins\Watermark;

$wm   = new GD('watermark.png');
$thumb = new GD('photo.jpg', [], [
    new Watermark($wm, 'bottom right', opacity: 75)
]);

$thumb->resize(800, 0)->show();
```

Plugins are invoked automatically in registration order right before `show()` or `save()` is called.

## Writing Your Own

See [[Plugin Development]] for a walkthrough of how to build a custom plugin.