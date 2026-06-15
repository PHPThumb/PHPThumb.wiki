# Troubleshooting

A collection of common issues and their solutions when using PHPThumb. If your problem isn't listed here, please open an issue with reproduction details.

---

## Table of Contents

- [Garbled PNG/JPEG output](#garbled-pngjpeg-output)
- [TypeError: must be of type PHPThumb\GdImage](#typeerror-must-be-of-type-phpthumbgdimage)
- [Call to undefined function imagecreatefrom*](#call-to-undefined-function-imagecreatefrom)
- [Image file is invalid/corrupted](#image-file-is-invalidcorrupted)
- [Watermark doesn't appear](#watermark-doesnt-appear)
- [Memory exhausted errors](#memory-exhausted-errors)
- [Image rotation produces black borders](#image-rotation-produces-black-borders)
- [show() outputs nothing in CLI](#show-outputs-nothing-in-cli)
- [save() throws File is not writeable](#save-throws-file-is-not-writeable)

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

---

## Image file is invalid/corrupted

### Symptoms
```
Exception: The image file is invalid, corrupted, or the required [FORMAT] codec
is not available in the GD library.
```

Thrown by `GD::__construct()` when `imagecreatefrom*()` returns `false`.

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

**Format support missing**: See [Call to undefined function imagecreatefrom*](#call-to-undefined-function-imagecreatefrom) above.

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

**PNG alpha transparency issues**: `imagecopymerge()` doesn't handle alpha channels well. For PNG watermarks with transparency, the watermark may appear over a black or solid background.

Workaround: pre-flatten the watermark against white or transparent background before applying.

**Position string parsing**: Valid position keywords are combinations of:

- Horizontal: `left`, `west`, `right`, `east`, or omit for center
- Vertical: `top`, `north`, `upper`, `bottom`, `south`, `lower`, or omit for center

Examples: `'bottom right'`, `'top left'`, `'center'`, `'east'` (right-center)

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
$thumb = new GD($source);
$thumb->resize(2000, 0); // Cap maximum dimension first
$thumb->crop(0, 0, 2000, 1500);
$thumb->save($output);
```

**Use Imagick for large images**: ImageMagick is generally more memory-efficient for large files and supports stream-based processing.

**Save intermediate results to disk** rather than keeping multiple PHPThumb instances in memory.

---

## Image rotation produces black borders

### Symptoms
After `rotateImageNDegrees()`, the image has black triangles in the corners where rotation expanded the canvas.

### Cause
`imagerotate()` fills new areas with the color index `0`, which is black for true-color images unless you pass a background color.

### Solution
This is a known limitation of GD's `imagerotate()`. Workarounds:

1. Pre-crop to a square before rotating
2. Add a colored border around the rotated image to hide the artifacts
3. Use Imagick for rotation, which handles this properly

PHPThumb's `rotateImageNDegrees()` uses `0` as the background. If you need a different color, you may need to subclass or patch.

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
$thumb = new GD($source, ['correctPermissions' => true]);
```

> ⚠️ This is a security concern — only use in trusted environments.

**SELinux/AppArmor**: On systems with mandatory access control, even `chmod 777` won't help. Check audit logs and adjust policies:

```bash
sudo ausearch -m avc -ts recent | grep httpd
```

---

## Contributing

Found an issue not listed here? Please open an issue or submit a PR to this wiki page. Include:

- PHPThumb version
- PHP version (`php -v`)
- GD/Imagick versions (`php -i | grep -i gd` or `php -i | grep -i imagick`)
- Minimal code to reproduce
- Error message and stack trace