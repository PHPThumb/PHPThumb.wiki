# Plugin Development

A plugin is a small class that receives the active `PHPThumb` instance and modifies it. Plugins implement `PHPThumb\PluginInterface`, which has a single method:

```php
namespace PHPThumb;

interface PluginInterface
{
    public function execute(PHPThumb $phpthumb): PHPThumb;
}
```

Plugins are invoked by `show()`, `save()` and `getImageAsString()` on both `\PHPThumb\GD` and `\PHPThumb\Imagick`, in the order they were registered. They run **after** all chained manipulations, so they see the final working image.

> **The stack runs at most once per instance.** The first output call applies the plugins; every later call reuses the already-plugged image. Without this guard a watermark would be composited twice when you both stream and save the same thumb. The "already run" flag is set *before* the plugins run, so a plugin that throws will not be re-applied on a later call.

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
        return $phpthumb->grayscale();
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

Both backends implement `grayscale()`, so no `instanceof` check is needed. (The abstract `\PHPThumb\PHPThumb` base class does not declare it, so a static analyser may flag the call — add an `instanceof` branch or an ignore annotation if that bothers you.)

> **Don't use `imageFilter()` for a portable effect.** The two backends take completely different constants: GD takes PHP's `IMG_FILTER_*`, Imagick takes `\PHPThumb\Imagick::FILTER_*` — the legacy ImageMagick 6 filter ids, `0`–`12`. The numeric values collide: `IMG_FILTER_GRAYSCALE` is `1`, which is `\PHPThumb\Imagick::FILTER_POINT`, a no-op. The same call therefore either does the wrong thing or throws an `InvalidArgumentException` ("Unknown Imagick filter"). Use the named wrappers — `grayscale()`, `brightness()`, `contrast()`, `blur()`, `pixelate()`, `edgeDetect()`, `emboss()`, `smooth()` — which exist on both backends, or branch on the backend.

## Backend-Aware Plugins

The `$phpthumb` argument is typed as the abstract `\PHPThumb\PHPThumb`, but at runtime it's always either a `\PHPThumb\GD` or a `\PHPThumb\Imagick` instance. If your plugin needs to do backend-specific work, check with `instanceof`:

```php
public function execute(PHPThumb $phpthumb): PHPThumb
{
    if ($phpthumb instanceof \PHPThumb\Imagick) {
        // ImageMagick-only: strip all profiles and comments from the output.
        $image = $phpthumb->getOldImage();
        $image->stripImage();
        $phpthumb->setOldImage($image);

        return $phpthumb;
    }

    // GD has no equivalent — leave the image untouched.
    return $phpthumb;
}
```

The bundled [[Plugins - Reflection|Reflection]], [[Plugins - Trim|Trim]], and [[Plugins - Watermark|Watermark]] plugins all use this pattern.

Pure-API plugins that only call methods like `resize()`, `crop()`, `grayscale()` or `sharpen()` work on both backends with no `instanceof` check needed — but be aware that `brightness()`, `contrast()`, `blur()` and `smooth()` are not calibrated against each other, so the visual result differs slightly.

## What You Have Access To

You can:

* Call any chained manipulation method (`resize()`, `crop()`, `grayscale()`, `sharpen()`, …).
* Read and write `getOldImage()` / `setOldImage()` — the underlying image. GD's setter requires a `\GdImage` and Imagick's requires an `\Imagick`, so the two are **not** interchangeable; passing the wrong one is a `TypeError`.
* Read and write `getWorkingImage()` / `setWorkingImage()` — the in-progress image, with the same typing caveat. Note that Imagick only populates this transiently (in `pad()`), so `getWorkingImage()` is normally `null` on that backend; `getOldImage()` is the one to use.
* Read and write `getCurrentDimensions()` / `setCurrentDimensions()`.
* Read `getFormat()` and the full `getOptions()` array, and change options with `setOptions()` — though options only take effect on subsequent operations.
* Change the output format with `setFormat()`. On GD the format must be one of AVIF, GIF, JPEG, JPG, PNG or WEBP, or `save()` throws an `InvalidArgumentException`.

If you replace the image, **always** update the dimensions to match — otherwise subsequent operations will miscalculate.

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

Note that the Reflection plugin's Imagick branch fills a **new canvas** with opaque white and composites onto it, so a PNG's transparent areas become white in the reflection region — on both backends. If your plugin builds a new canvas, you decide that canvas's background and alpha yourself.

## Tips

* **Always return the `$phpthumb`** instance from `execute()`. Even though the plugin is invoked as a side effect of `show()`/`save()`, returning the instance keeps the method composable for future use.
* **Update dimensions whenever you replace the image.** Other code (and any plugins that run after yours) relies on `getCurrentDimensions()`.
* **Don't call `show()` or `save()` from inside a plugin.** The output methods run the plugin stack, so calling them from `execute()` recurses. `executePlugins()` is `protected` for the same reason — plugins do their work and return.
* **On the GD backend, use `imageflip()`** when available — the bundled `Reflection` plugin falls back to a row-copy implementation for older GD builds. (The `flip()` *method* on the backend itself has no such fallback and throws a `RuntimeException` on builds without `imageflip()`.)
* **Preserve alpha** when working with PNG sources. On the GD backend that's `imagealphablending($im, false); imagesavealpha($im, true);`. The Imagick backend needs no manual alpha handling when compositing onto an existing image — but it does if you create a new canvas.
* **Clean up Imagick resources** you create yourself. The bundled plugins call `clear()` and `destroy()` on any temporary `\Imagick` instances; if you allocate one, free it before returning.

That's all there is to it — implement the interface, return the instance, and you're done.