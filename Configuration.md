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
| `jpegQuality`           | `int\|null`     | `100`                | ✅ | ✅      | JPEG output quality (0–100). Higher = better quality, larger file. `null` = the codec's own default. |
| `jxlQuality`            | `int\|null`     | `90`                 | ❌ | ✅      | JPEG XL output quality (0–100). Independent of `jpegQuality`. `null` = the codec's own default.       |
| `webpQuality`           | `int\|null`     | `100`                | ✅ | ✅      | WebP output quality (0–100). `null` = the codec's own default.                                       |
| `avifQuality`           | `int\|null`     | `100`                | ✅ | ✅      | AVIF output quality (0–100). `null` = the codec's own default.                                       |
| `qualityPreset`         | `string`        | —                    | ✅ | ✅      | Shortcut that applies a named quality preset (`off`, `max`, `high`, `medium`, `low`). See [[Quality Presets]]. |
| `correctPermissions`    | `bool`          | `false`              | ✅ | ✅      | Attempt to `chmod` the target directory to 0777 if it isn't writable.                                |
| `preserveAlpha`         | `bool`          | `true`               | ✅ | ⚠️      | Preserve PNG alpha channel. Honored by GD; on the Imagick backend Imagick's own alpha handling always applies. |
| `alphaMaskColor`        | `array`         | `[255, 255, 255]`    | ✅ | ⚠️      | RGB color used for the PNG alpha mask. GD-only; Imagick has no equivalent option.                    |
| `preserveTransparency`  | `bool`          | `true`               | ✅ | ⚠️      | Preserve transparency in GIF and WebP. GD-only; Imagick has no equivalent option.                    |
| `transparencyMaskColor` | `array`         | `[0, 0, 0]`          | ✅ | ⚠️      | RGB color used for the GIF transparency mask. GD-only; Imagick has no equivalent option.             |
| `interlace`             | `bool\|null`    | `null`               | ✅ | ❌      | `true` enables interlaced/progressive output, `false` disables it, `null` uses the backend's default. **GD-only** — the Imagick backend always uses the format's default interlacing. |
| `sharpenAmount`         | `int`           | `50`                 | ✅ | ✅      | Default sharpening strength (0–100) used by `sharpen()` when it is called without an argument. Setting this option does not by itself apply sharpening to the image — call `sharpen()` for that. An explicit argument to `sharpen()` overrides it. |
| `textFont`              | `string\|null`  | `null`               | ✅ | ✅      | Default TTF font path or fontconfig family name used by `text()` when the per-call `options.font` is not provided. On Imagick this can also be a built-in font name (e.g. `"Courier"`). |
| `textDefaultSize`       | `int`           | `12`                 | ✅ | ✅      | Default font size used by `text()` when the per-call `options.size` is not provided.                  |

If you write code that needs to run against both backends, stick to the options marked ✅ — the others will be silently ignored on the backend that doesn't honor them.

> **`roundedCorners()` always preserves alpha on GD.** The `preserveAlpha` option governs the *resize* path; `roundedCorners()` enables alpha output unconditionally, because the transparent corners are the whole point of the call. Setting `preserveAlpha` to `false` does not turn them opaque.

> **`qualityPreset` is a shortcut, not a stored option.** It is consumed by `setOptions()` and expanded into the individual per-format quality options. It does not appear in `getOptions()` output. Because the preset is expanded *before* your own options, an explicit per-format value always wins over the preset:
>
> ```php
> $thumb = new \PHPThumb\Imagick('photo.jpg', [
>     'qualityPreset' => 'low',
>     'jpegQuality'   => 92,   // overrides the preset for JPEG only
> ]);
> ```

### `null` vs `0` for the quality options

All four quality options accept `null`, which means **"apply no quality setting"** and leaves the codec's own default in place. This is **not** the same as a quality of `0`:

- **GD** — `null` maps to the `-1` sentinel that `imagejpeg()`, `imagewebp()` and `imageavif()` accept for "use the default".
- **Imagick** — `null` skips the `setImageCompressionQuality()` call entirely.

```php
// Codec default
$thumb = new \PHPThumb\GD('photo.jpg', ['jpegQuality' => null]);

// Explicit quality of 0 (passed through to the codec)
$thumb = new \PHPThumb\GD('photo.jpg', ['jpegQuality' => 0]);
```

### Quality options are per-format, not interchangeable

The 0–100 scale is **not** comparable between codecs. Each maps it onto a different internal parameter:

| Format | Codec parameter | Notes |
|--------|-----------------|-------|
| JPEG | libjpeg quantization table scale | `100` is still **lossy** (DCT rounding, chroma subsampling) |
| WebP | libwebp VBR quality target | `100` is still **lossy** |
| AVIF | AV1 quantizer (0–63, inverted) | `100` selects quantizer `0` — **mathematically lossless** |
| JXL | libjxl `distance` (inverted) | `100` selects distance `0` — **mathematically lossless** |

Because the curves differ, `quality 80` in JPEG and `quality 80` in JXL are two different things that merely share an integer. At comparable perceptual quality, typical file sizes rank roughly:

```
JXL ≈ AVIF  <  WebP  <  JPEG
```

This is why each format has its own option — and why `jxlQuality` deliberately does **not** fall back to `jpegQuality`. Reusing one format's setting for another silently mis-sets the encoder.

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

## Quality Presets

Because the raw numbers aren't interchangeable between codecs, PHPThumb ships with a small table of **presets** that pick per-codec values producing a comparable *perceptual* result. Apply one with a single call:

```php
<?php
$thumb = new \PHPThumb\GD('/path/to/image.jpg');
$thumb->setQualityPreset('medium')
      ->resize(800, 0)
      ->save('photo.webp', 'WEBP');
```

Or via the constructor / `setOptions()`:

```php
<?php
$thumb = new \PHPThumb\GD('/path/to/image.jpg', [
    'qualityPreset' => 'medium',
]);
```

### Available presets

| Preset   | jpeg    | webp    | avif    | jxl     | Meaning                                              |
| -------- | ------- | ------- | ------- | ------- | ---------------------------------------------------- |
| `off`    | `null`  | `null`  | `null`  | `null`  | No quality applied; each codec's own default.        |
| `max`    | `100`   | `100`   | `100`   | `100`   | Maximum quality each codec offers.                   |
| `high`   | `90`    | `88`    | `65`    | `90`    | Visually near-lossless.                              |
| `medium` | `80`    | `78`    | `50`    | `78`    | Good quality; typical for web delivery.              |
| `low`    | `65`    | `62`    | `35`    | `62`    | Aggressive compression; small files.                 |

Notes:

- The top tier is named **`max`**, not `lossless` — JPEG and WebP remain lossy at their maximum quality; only AVIF and JXL can reach true lossless.
- GD has no JPEG XL codec, so presets leave `jxlQuality` untouched on the GD backend.
- Preset names are matched case-insensitively after trimming (`'MAX'`, `' Max '` both work). An unknown name throws `\InvalidArgumentException`.

### Inspecting the table

```php
<?php
\PHPThumb\PHPThumb::getQualityPresets();
// ['off', 'max', 'high', 'medium', 'low']

\PHPThumb\PHPThumb::getQualityPreset('high');
// ['jpeg' => 90, 'webp' => 88, 'avif' => 65, 'jxl' => 90]
```

### Tuning it yourself

The preset values are starting points, not gospel — validate them against your own content. Two things shift the result significantly at an identical quality number:

- **Encoder effort/speed** — AVIF and JXL can be tuned with `heic:speed` / `jxl:effort` defines; slower encoding usually means smaller files.
- **Chroma subsampling** — affects JPEG and WebP heavily at lower qualities, independently of the quality number.

To measure on your build and content, compare against a lossless PNG reference (not the source JPEG, or you'll measure the source JPEG's own artifacts):

```bash
SRC=reference.png

for fmt in jpg webp avif jxl; do
    echo "=== $fmt ==="
    for q in 40 50 60 70 80 90 100; do
        magick "$SRC" -quality "$q" "/tmp/t.$fmt" 2>/dev/null || continue
        size=$(stat -c%s "/tmp/t.$fmt")
        ssim=$(magick compare -metric SSIM "$SRC" "/tmp/t.$fmt" null: 2>&1 | awk '{print $1}')
        printf "  q=%-4s %9d bytes   SSIM=%s\n" "$q" "$size" "$ssim"
    done
done
```

Then pick, for each format, the lowest quality whose SSIM still clears your threshold (e.g. `0.98`). Those are your real per-format constants — set them with the individual quality options.

## Per-Call Options (text only)

The `text()` method is the only manipulation method that accepts per-call options. See [text overlay in the GD API](./GD-API#text-overlay) for the full reference. The `lineHeight` option (multiplier on `size` for multi-line spacing) is the most recent addition and works identically on both backends.