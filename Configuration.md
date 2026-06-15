# Configuration

PHP Thumb has very little required configuration. In most cases the defaults are fine — but there are a few knobs worth knowing about.

## PHP Configuration

You shouldn't need to change anything in `php.ini` to use the library, but image manipulation is memory- and CPU-intensive. For large images (modern photos can easily be 10–50 MB), raise PHP's memory limit:

```ini
memory_limit = 256M
```

A rough rule of thumb is at least 10× the largest expected source image's file size.

## Library Options

Options are passed to the constructor as the second argument:

```php
<?php
$thumb = new \PHPThumb\GD('/path/to/image.jpg', [
    'resizeUp'    => true,
    'jpegQuality' => 80,
]);
```

Only the keys you provide are overridden — everything else keeps its default.

### Available Options

| Option                  | Type            | Default              | Description                                                                                          |
| ----------------------- | --------------- | -------------------- | ---------------------------------------------------------------------------------------------------- |
| `resizeUp`              | `bool`          | `false`              | Allow upscaling images smaller than the target dimensions.                                           |
| `jpegQuality`           | `int`           | `100`                | JPEG output quality (1–100). Higher = better quality, larger file.                                   |
| `webpQuality`           | `int`           | `100`                | WebP output quality (1–100).                                                                         |
| `avifQuality`           | `int`           | `100`                | AVIF output quality (1–100).                                                                         |
| `correctPermissions`    | `bool`          | `false`              | Attempt to `chmod` the target directory to 0777 if it isn't writable.                                |
| `preserveAlpha`         | `bool`          | `true`               | Preserve PNG alpha channel.                                                                          |
| `alphaMaskColor`        | `array`         | `[255, 255, 255]`    | RGB color used for the PNG alpha mask.                                                               |
| `preserveTransparency`  | `bool`          | `true`               | Preserve transparency in GIF and WebP.                                                               |
| `transparencyMaskColor` | `array`         | `[0, 0, 0]`          | RGB color used for the GIF transparency mask.                                                        |
| `interlace`             | `bool\|null`    | `null`               | `true` enables interlaced/progressive output, `false` disables it, `null` uses GD's default.         |

### Example

```php
<?php
$options = [
    'resizeUp'           => true,
    'jpegQuality'        => 85,
    'webpQuality'        => 85,
    'correctPermissions' => true,
    'preserveAlpha'      => true,
];

$thumb = new \PHPThumb\GD('/path/to/image.jpg', $options);
```