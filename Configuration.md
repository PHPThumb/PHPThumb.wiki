# Configuration

PHP Thumb has very little required configuration. In most cases the defaults are fine — but there are a few knobs worth knowing about.

## PHP Configuration

You shouldn't need to change anything in `php.ini` to use the library, but image manipulation is memory- and CPU-intensive. For large images (modern photos can easily be 10–50 MB), raise PHP's memory limit:

```ini
memory_limit = 256M
```

A rough rule of thumb is at least 10× the largest expected source image's file size. The Imagick backend is generally less memory-hungry on very large images thanks to ImageMagick's tile-based processing — see [[Backends]].

## Library Options

Options are passed to the constructor as the second argument:

```php
<?php
$thumb = new \PHPThumb\GD('/path/to/image.jpg', [
    'resizeUp'    => true,
    'jpegQuality' => 80,
]);

// or with the Imagick backend:
$thumb = new \PHPThumb\Imagick('/path/to/image.jpg', [
    'resizeUp'    => true,
    'jpegQuality' => 80,
]);
```

Only the keys you provide are overridden — everything else keeps its default. The option keys and semantics are identical for both backends.

### Available Options

| Option                  | Type            | Default              | GD | Imagick | Description                                                                                          |
| ----------------------- | --------------- | -------------------- | -- | ------- | ---------------------------------------------------------------------------------------------------- |
| `resizeUp`              | `bool`          | `false`              | ✅ | ✅      | Allow upscaling images smaller than the target dimensions.                                           |
| `jpegQuality`           | `int`           | `100`                | ✅ | ✅      | JPEG output quality (1–100). Higher = better quality, larger file.                                   |
| `jxlQuality`           | `int`           | `100`                | ❌ | ✅      | JXL output quality (1–100). Higher = better quality, larger file.                                   |
| `webpQuality`           | `int`           | `100`                | ✅ | ✅      | WebP output quality (1–100).                                                                         |
| `avifQuality`           | `int`           | `100`                | ✅ | ✅      | AVIF output quality (1–100).                                                                         |
| `correctPermissions`    | `bool`          | `false`              | ✅ | ✅      | Attempt to `chmod` the target directory to 0777 if it isn't writable.                                |
| `preserveAlpha`         | `bool`          | `true`               | ✅ | ⚠️      | Preserve PNG alpha channel. Honored by GD; on the Imagick backend Imagick's own alpha handling always applies. |
| `alphaMaskColor`        | `array`         | `[255, 255, 255]`    | ✅ | ⚠️      | RGB color used for the PNG alpha mask. GD-only; Imagick has no equivalent option.                    |
| `preserveTransparency`  | `bool`          | `true`               | ✅ | ⚠️      | Preserve transparency in GIF and WebP. GD-only; Imagick has no equivalent option.                    |
| `transparencyMaskColor` | `array`         | `[0, 0, 0]`          | ✅ | ⚠️      | RGB color used for the GIF transparency mask. GD-only; Imagick has no equivalent option.             |
| `interlace`             | `bool\|null`    | `null`               | ✅ | ❌      | `true` enables interlaced/progressive output, `false` disables it, `null` uses the backend's default. **GD-only** — the Imagick backend always uses the format's default interlacing. |
| `sharpenAmount`         | `int`           | `50`                 | ✅ | ✅      | Default strength passed to `sharpen()` when called without an argument. Used internally by `sharpen()`; setting this option does not by itself apply sharpening to the image. |
| `textFont`              | `string\|null`  | `null`               | ✅ | ✅      | Default TTF font path or fontconfig family name used by `text()` when the per-call `options.font` is not provided. On Imagick this can also be a built-in font name (e.g. `"Courier"`). |
| `textDefaultSize`       | `int`           | `12`                 | ✅ | ✅      | Default font size used by `text()` when the per-call `options.size` is not provided.                  |

If you write code that needs to run against both backends, stick to the options marked ✅ — the others will be silently ignored on the backend that doesn't honor them.

### Example

```php
<?php
$options = [
    'resizeUp'           => true,
    'jpegQuality'        => 85,
    'webpQuality'        => 85,
    'correctPermissions' => true,
];

$thumb = new \PHPThumb\GD('/path/to/image.jpg', $options);
// or
// $thumb = new \PHPThumb\Imagick('/path/to/image.jpg', $options);
```

## Per-Call Options (text only)

The `text()` method is the only manipulation method that accepts per-call options. See [text overlay in the GD API](./GD-API#text-overlay) for the full reference. The `lineHeight` option (multiplier on `size` for multi-line spacing) is the most recent addition and works identically on both backends.