# Plugin Development

A plugin is a small class that receives the active `PHPThumb` instance and modifies it. Plugins implement `PHPThumb\PluginInterface`, which has a single method:

```php
namespace PHPThumb;

interface PluginInterface
{
    public function execute(PHPThumb $phpthumb): PHPThumb;
}
```

Plugins are invoked by `GD::show()` and `GD::save()` in the order they were registered. They run **after** all chained manipulations, so they see the final working image.

## The Bare Minimum

```php
<?php

namespace App\Thumb\Plugins;

use PHPThumb\PHPThumb;
use PHPThumb\PluginInterface;

class Grayscale implements PluginInterface
{
    public function execute(PHPThumb $phpthumb): PHPThumb
    {
        return $phpthumb->imageFilter(IMG_FILTER_GRAYSCALE);
    }
}
```

Register it like any other plugin:

```php
$thumb = new \PHPThumb\GD('photo.jpg', [], [
    new \App\Thumb\Plugins\Grayscale()
]);
$thumb->show();
```

## What You Have Access To

The `$phpthumb` argument is the underlying `\PHPThumb\GD` instance. You can:

* Call any chained manipulation method (`resize()`, `crop()`, `imageFilter()`, …).
* Read and write `getOldImage()` / `setOldImage()` — the underlying GD resource.
* Read and write `getWorkingImage()` / `setWorkingImage()` — the in-progress GD resource.
* Read and write `getCurrentDimensions()` / `setCurrentDimensions()`.
* Read `getFormat()` and the full `getOptions()` array.

If you replace the image resource, **always** update the dimensions to match — otherwise subsequent operations will miscalculate.

## A Real-World Example — Reflection

The bundled `Reflection` plugin demonstrates the full pattern. Here's the structure:

```php
<?php

namespace PHPThumb\Plugins;

use PHPThumb\PHPThumb;
use PHPThumb\PluginInterface;

class Reflection implements PluginInterface
{
    protected int $percent;
    protected int $reflection;
    protected int $white;
    protected bool $border;
    protected string $border_color;

    public function __construct(
        int $percent = 50,
        int $reflection = 50,
        int $white = 80,
        bool $border = false,
        string $border_color = '#FFFFFF'
    ) {
        $this->percent      = $percent;
        $this->reflection   = $reflection;
        $this->white        = $white;
        $this->border       = $border;
        $this->border_color = $border_color;
    }

    public function execute(PHPThumb $phpthumb): PHPThumb
    {
        $current_dimensions = $phpthumb->getCurrentDimensions();
        $options            = $phpthumb->getOptions();

        $width             = $current_dimensions['width'];
        $height            = $current_dimensions['height'];
        $reflection_height = intval($height * ($this->reflection / 100));
        $new_height        = $height + $reflection_height;
        $reflected_part    = $height * ($this->percent / 100);

        // 1. Build a new canvas that holds image + reflection.
        $working_image = imagecreatetruecolor($width, $new_height);
        // … alpha setup …

        // 2. Copy the original image onto the top half.
        imagecopy($working_image, $phpthumb->getOldImage(), 0, 0, 0, 0, $width, $height);

        // 3. Build the reflection in the bottom half, then flip & fade it.
        // …

        // 4. Push the result back into the PHPThumb instance.
        $phpthumb->setOldImage($working_image);
        $phpthumb->setCurrentDimensions([
            'width'  => $width,
            'height' => $new_height,
        ]);

        return $phpthumb;
    }
}
```

## Tips

* **Always return the `$phpthumb`** instance from `execute()`. Even though the plugin is invoked as a side effect of `show()`/`save()`, returning the instance keeps the method composable for future use.
* **Update dimensions whenever you replace the image.** Other code (and any plugins that run after yours) relies on `getCurrentDimensions()`.
* **Use `imageflip()`** when available — the bundled `Reflection` plugin falls back to a row-copy implementation for older GD builds.
* **Preserve alpha** when working with PNG sources: `imagealphablending($im, false); imagesavealpha($im, true);`.

That's all there is to it — implement the interface, return the instance, and you're done.