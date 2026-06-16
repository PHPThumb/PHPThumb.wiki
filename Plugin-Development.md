# Plugin Development

A plugin is a small class that receives the active `PHPThumb` instance and modifies it. Plugins implement `PHPThumb\PluginInterface`, which has a single method:

```php
namespace PHPThumb;

interface PluginInterface
{
    public function execute(PHPThumb $phpthumb): PHPThumb;
}
```

Plugins are invoked by `show()` and `save()` on both `\PHPThumb\GD` and `\PHPThumb\Imagick`, in the order they were registered. They run **after** all chained manipulations, so they see the final working image.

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

## Backend-Aware Plugins

The `$phpthumb` argument is typed as the abstract `\PHPThumb\PHPThumb`, but at runtime it's always either a `\PHPThumb\GD` or `\PHPThumb\Imagick` instance. If your plugin needs to do backend-specific work (e.g. call an Imagick-only API), check with `instanceof`:

```php
public function execute(PHPThumb $phpthumb): PHPThumb
{
    if ($phpthumb instanceof \PHPThumb\Imagick) {
        $imagick = $phpthumb->getOldImage();
        $imagick->transformImageColorspace(\Imagick::COLORSPACE_GRAY);
        $phpthumb->setOldImage($imagick);
        return $phpthumb;
    }

    // GD fallback
    return $phpthumb->imageFilter(IMG_FILTER_GRAYSCALE);
}
```

The bundled [[Plugins - Reflection|Reflection]], [[Plugins - Trim|Trim]], and [[Plugins - Watermark|Watermark]] plugins all use this pattern. Pure-API plugins that only call methods like `imageFilter()`, `resize()`, or `crop()` work identically on both backends with no `instanceof` check needed.

## What You Have Access To

You can:

* Call any chained manipulation method (`resize()`, `crop()`, `imageFilter()`, …).
* Read and write `getOldImage()` / `setOldImage()` — the underlying image resource. The return type is `\GdImage` on the GD backend and `\Imagick` on the Imagick backend.
* Read and write `getWorkingImage()` / `setWorkingImage()` — the in-progress image resource.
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
        // Dispatch to the right backend.
        if ($phpthumb instanceof \PHPThumb\Imagick) {
            return $this->executeImagick($phpthumb);
        }

        return $this->executeGD($phpthumb);
    }

    // executeGD() and executeImagick() do the backend-specific work,
    // then push their result back into the PHPThumb instance via
    // setOldImage() and setCurrentDimensions().
}
```

## Tips

* **Always return the `$phpthumb`** instance from `execute()`. Even though the plugin is invoked as a side effect of `show()`/`save()`, returning the instance keeps the method composable for future use.
* **Update dimensions whenever you replace the image.** Other code (and any plugins that run after yours) relies on `getCurrentDimensions()`.
* **On the GD backend, use `imageflip()`** when available — the bundled `Reflection` plugin falls back to a row-copy implementation for older GD builds.
* **Preserve alpha** when working with PNG sources. On the GD backend that's `imagealphablending($im, false); imagesavealpha($im, true);`. The Imagick backend handles alpha automatically.
* **Clean up Imagick resources** you create yourself. The bundled plugins call `clear()` and `destroy()` on any temporary `\Imagick` instances; if you allocate one, free it before returning.

That's all there is to it — implement the interface, return the instance, and you're done.