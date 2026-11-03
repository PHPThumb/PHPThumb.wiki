# Troubleshooting

A collection of common issues and their solutions when using PHPThumb. If your problem isn't listed here, please open an issue with reproduction details.

---

## Garbled PNG/JPEG output

### Symptoms
- Browser shows broken image icon
- Image data starts with `?PNG IHDR` mixed with other text/HTML
- File downloads but won't open in image viewers
- Image appears as part of a larger HTML page

### Cause
Output buffering is active when `show()` is called. PHPThumb's `show()` sends headers (`Content-type: image/png`) and outputs image bytes, but if an output buffer is open:

1. The image bytes are captured by the buffer instead of going directly to the browser
2. `header()` calls may fail with "headers already sent" warnings
3. Any HTML/text output that was already in the buffer gets prepended or appended to the image bytes

This commonly happens inside MVC frameworks, CMSes, or template engines that wrap actions in `ob_start()`/`ob_get_clean()` (WackoWiki, WordPress in some configurations, custom frameworks, etc.).

### Solution
Clean all output buffers before calling `show()`:

```php
while (ob_get_level() > 0) {
    ob_end_clean();
}

// Now safe to output the image
$thumb->resize(800, 0)->show();
exit; // prevent further framework processing
```

### Detection
Confirm buffering is the cause by adding a debug line:

```php
echo "Buffer level: " . ob_get_level();
exit;
```

If you see this text in the browser *before* the image output, buffering is the culprit.

This applies to **both** `\PHPThumb\GD` and `\PHPThumb\Imagick`.

---

## TypeError: must be of type PHPThumb\GdImage

### Symptoms
```
Fatal error: Uncaught TypeError:
PHPThumb\GD::setWorkingImage(): Argument #1 ($working_image)
must be of type PHPThumb\GdImage, GdImage given
```

### Cause
You're using PHPThumb 2.3.7 or earlier. The class has a typo in the type hints: `GdImage` (without the leading backslash) resolves to `PHPThumb\GdImage` (which doesn't exist) instead of the native PHP `\GdImage` class returned by `imagecreatefrom*()` functions.

This affects `Watermark`, `Reflection`, and `Trim` plugins which call `setWorkingImage()` and `setOldImage()`.

### Solution
Upgrade to PHPThumb 2.3.8 or later.

### Workaround for older versions
Add a class alias at the top of your bootstrap:

```php
if (!class_exists('PHPThumb\GdImage', false)) {
    class_alias(\GdImage::class, 'PHPThumb\GdImage');
}
```

---

## RuntimeException: The Imagick extension is required

### Symptoms
```
RuntimeException: The Imagick extension is required to use PHPThumb\Imagick.
Install ext-imagick or use PHPThumb\GD instead.
```

### Cause
You instantiated `\PHPThumb\Imagick` but the `ext-imagick` PECL extension is not loaded.

### Solution
Install ext-imagick:

- **Debian/Ubuntu**: `sudo apt install php-imagick` (or a versioned package like `php8.2-imagick`)
- **macOS (Homebrew)**: `pecl install imagick` (after `brew install imagemagick`)
- **Windows**: enable `php_imagick.dll` in `php.ini` and ensure the ImageMagick libraries are on the DLL search path
- **From source**: `pecl install imagick`

Then restart PHP-FPM / your web server, and verify with `php -m | grep imagick`.

If you can't install ext-imagick, switch to the GD backend — see [[Backends]].

---

## Call to undefined function imagecreatefrom*

### Symptoms
```
Fatal error: Uncaught Error: Call to undefined function imagecreatefromwebp()
```

### Cause
Your PHP build was compiled without support for the image format you're trying to load. Different distributions and PHP versions ship with different format support.

### Solution
Check your GD support:

```php
print_r(gd_info());
```

The output shows which formats are compiled in. To enable:

- **Debian/Ubuntu**: `sudo apt install php-gd` (or specific version like `php8.2-gd`)
- **From source**: recompile PHP with `--with-avif`, `--with-webp`, `--with-jpeg` flags
- **Windows**: enable the appropriate `php_gd2.dll` extension and ensure the format DLLs are present

Then restart your web server or PHP-FPM.

This is GD-specific. On the Imagick backend, format support is determined by your ImageMagick build — see [[Installation#format-support-matrix]].

---

## Image file is invalid/corrupted

### Symptoms
```
Exception: The image file is invalid, corrupted, or the required [FORMAT] codec
is not available in the GD library.
```

Thrown by `GD::__construct()` when `imagecreatefrom*()` returns `false`.

The Imagick backend surfaces the same condition as an `\Exception` from `\Imagick::readImage()`.

### Causes & Solutions

**Wrong format detection**: PHPThumb uses `getimagesize()` to detect format. If the file is corrupt, encoded unusually, or not actually an image despite the extension, detection fails.

```php
// Verify before passing to PHPThumb
$info = @getimagesize($path);
if ($info === false) {
    throw new \Exception("Not a valid image: $path");
}
```

**Permissions**: PHP can't read the file.

```bash
chmod 644 /path/to/image.png
chown www-data:www-data /path/to/image.png
```

**Format support missing**: See [Call to undefined function imagecreatefrom*](#call-to-undefined-function-imagecreatefrom) above (GD), or check your ImageMagick build with `php -r "print_r((new \Imagick())->queryFormats());"` (Imagick).

**Remote URLs blocked**: `allow_url_fopen` must be enabled in `php.ini` to load images from URLs:

```ini
allow_url_fopen = On
```

---

## Watermark doesn't appear

### Symptoms
- Watermark plugin runs without error but no watermark is visible
- Watermark appears off-screen or at unexpected coordinates

### Solutions

**Watermark larger than base image**: If the watermark dimensions exceed the base image dimensions, `calculatePosition()` can produce negative coordinates. Check:

```php
$wm = new GD($watermark_path);
$wm_dims = $wm->getCurrentDimensions();

$base = new GD($source_path);
$base_dims = $base->getCurrentDimensions();

if ($wm_dims['width'] > $base_dims['width']
 || $wm_dims['height'] > $base_dims['height']) {
    // Resize watermark first or choose different position
}
```

**PNG alpha transparency issues**: `imagecopymerge()` doesn't handle alpha channels well. For PNG watermarks with transparency, the watermark may appear over a black or solid background. This is a GD limitation — on the Imagick backend alpha blending works correctly.

Workaround: pre-flatten the watermark against white or transparent background before applying.

**Position string parsing**: Valid position keywords are combinations of:

- Horizontal: `left`, `west`, `right`, `east`, or omit for center
- Vertical: `top`, `north`, `upper`, `bottom`, `south`, `lower`, or omit for center

Examples: `'bottom right'`, `'top left'`, `'center'`, `'east'` (right-center)

**Watermark source must be a PHPThumb instance**: As of PHPThumb 2.4, the Watermark constructor type-hints `GD|Imagick` for `$wm`. You can't pass a raw file path or a `\GdImage` / `\Imagick` directly — wrap it in a PHPThumb instance first:

```php
$wm = new \PHPThumb\GD('watermark.png');     // or \PHPThumb\Imagick
$thumb = new \PHPThumb\GD('photo.jpg', [], [new Watermark($wm)]);
```

---

## Memory exhausted errors

### Symptoms
```
Fatal error: Allowed memory size of 134217728 bytes exhausted
```

### Cause
GD operations work on entire images in memory. A 4000×3000 image at 32-bit color takes ~48MB just for one copy. Multiple intermediate copies during resize/crop can exhaust `memory_limit`.

### Solutions

**Increase memory limit** (quick fix):

```php
ini_set('memory_limit', '512M');
```

**Resize before processing**:

```php
$thumb = new \PHPThumb\GD($source);
$thumb->resize(2000, 0); // Cap maximum dimension first
$thumb->crop(0, 0, 2000, 1500);
$thumb->save($output);
```

**Use the Imagick backend for large images**: ImageMagick is generally more memory-efficient for large files and supports stream-based processing. Switching is a one-line change — see [[Backends]].

**Save intermediate results to disk** rather than keeping multiple PHPThumb instances in memory.

---

## Image rotation produces black borders

### Symptoms
After `rotateImageNDegrees()`, the image has black triangles in the corners where rotation expanded the canvas.

### Cause
On the GD backend, `imagerotate()` fills new areas with the color index `0`, which is black for true-color images unless you pass a background color. PHPThumb's `GD::rotateImageNDegrees()` does not currently expose this.

### Solution
The cleanest fix is to switch to the Imagick backend — `Imagick::rotateImage()` accepts an explicit fill color and there are no black-corner artifacts:

```php
$thumb = new \PHPThumb\Imagick($source);  // instead of \PHPThumb\GD
$thumb->rotateImageNDegrees(45);
$thumb->show();
```

On the Imagick backend the rotation fill color is taken from the `alphaMaskColor` option (default white `[255, 255, 255]`), so the new corners blend in naturally with most compositions.

If you must stay on GD, the workarounds are:

1. Pre-crop to a square before rotating
2. Add a colored border around the rotated image to hide the artifacts
3. Subclass `GD` and override `rotateImageNDegrees()` to call `imagerotate()` with a non-zero background

---

## show() outputs nothing in CLI

### Symptoms
`$thumb->show()` produces no output when running from command line.

### Cause
`show()` only sends `Content-type` headers when not in CLI mode:

```php
if (headers_sent() && php_sapi_name() != 'cli') {
    throw new RuntimeException('Cannot show image, headers have already been sent');
}
```

The image data is still echoed to stdout, but if you're capturing it via redirect or piping, behavior may vary.

### Solution
Use `getImageAsString()` instead of `show()` for CLI scripts:

```php
$data = $thumb->getImageAsString();
file_put_contents('/path/to/output.png', $data);
```

This works identically on `\PHPThumb\GD` and `\PHPThumb\Imagick`.

---

## save() throws File is not writeable

### Symptoms
```
RuntimeException: File not writeable: /path/to/output.png
```

### Solutions

**Directory permissions**: The *directory* containing the file must be writable by PHP, not just the file:

```bash
chmod 755 /path/to/output/dir
chown www-data:www-data /path/to/output/dir
```

**Enable auto-fix**: PHPThumb can attempt to chmod directories if you set the option:

```php
$thumb = new \PHPThumb\GD($source, ['correctPermissions' => true]);
// or
// $thumb = new \PHPThumb\Imagick($source, ['correctPermissions' => true]);
```

> ⚠️ This is a security concern — only use in trusted environments.

**SELinux/AppArmor**: On systems with mandatory access control, even `chmod 777` won't help. Check audit logs and adjust policies:

```bash
sudo ausearch -m avc -ts recent | grep httpd
```

---

## Loading from a binary string fails on Imagick

### Symptoms
```
Exception: Image file not found: <binary blob>
```

### Cause
You're passing raw image bytes to `\PHPThumb\Imagick::__construct()`. The Imagick backend does not detect the GD-style `STRING` format — it always tries to resolve the input as a file path or URL.

### Solution
Either:

1. Switch to the GD backend for this particular call:

```php
$thumb = new \PHPThumb\GD($bytes);  // STRING format auto-detected
```

2. Or write the bytes to a temp file and pass that to the Imagick backend:

```php
$tmp = tempnam(sys_get_temp_dir(), 'thumb');
file_put_contents($tmp, $bytes);
try {
    $thumb = new \PHPThumb\Imagick($tmp);
    // ... do work ...
} finally {
    @unlink($tmp);
}
```

See [[Backends]] for more on the GD/Imagick trade-offs.

---

## Imagick-specific error: ImageMagick does not support <FORMAT>

### Symptoms
```
Exception: Your ImageMagick installation does not support HEIC image types
```

### Cause
You're trying to load or save a format (commonly HEIC, JXL, TIFF, or RAW variants) that your local ImageMagick build wasn't compiled with. PHPThumb checks `Imagick::queryFormats()` up front for the source format, but `save()` doesn't validate the target format against this list — so this error can also surface when *saving* to an unsupported format.

### Solution
Check what's supported on your build:

```php
$imagick = new \Imagick();
print_r($imagick->queryFormats());
```

If the format you need is missing, install the corresponding ImageMagick delegate library (for HEIC, that's `libheif`; for JXL, `libjxl`; for TIFF, `libtiff`; etc.) and rebuild ImageMagick + ext-imagick.

As an alternative, the GD backend supports a fixed, well-known set of formats (JPEG, PNG, GIF, WEBP, AVIF) that map directly onto widely-available system libraries — see the [format support matrix](Installation#format-support-matrix).

---

## Contributing

Found an issue not listed here? Please open an issue or submit a PR to this wiki page. Include:

- PHPThumb version
- PHP version (`php -v`)
- Which backend you're using (`\PHPThumb\GD` or `\PHPThumb\Imagick`)
- GD/Imagick versions (`php -i | grep -i gd` or `php -i | grep -i imagick`)
- Minimal code to reproduce
- Error message and stack trace