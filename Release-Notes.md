[Release Notes](https://github.com/PHPThumb/PHPThumb/releases)

***

# 2.4.0 — Imagick backend

PHP Thumb now ships with a second backend, `\PHPThumb\Imagick`, alongside the existing `\PHPThumb\GD`. The two classes share an identical fluent API — switching backends is a one-line change at the `new` call.

**Highlights:**

* New `\PHPThumb\Imagick` class with the full set of manipulation methods (`resize`, `adaptiveResize*`, `crop`, `cropFromCenter`, `rotateImage*`, `pad`, `imageFilter`, `show`, `save`, `getImageAsString`).
* Additional format support: **BMP, HEIC, TIFF**, plus anything else your local ImageMagick build was compiled with.
* Higher-quality resampling and rotation than the GD backend.
* All bundled plugins ([[Plugins - Reflection|Plugins---Reflection]], [[Plugins - Trim|Plugins---Trim]], [[Plugins - Watermark|Plugins---Watermark]]) auto-dispatch to the matching backend branch.
* Watermark plugin now accepts a `GD|Imagick` instance as the watermark source — previously GD-only.
* New [[Backends]] wiki page with a side-by-side comparison and decision guide.
* `ext-gd` is no longer a hard Composer requirement; both `ext-gd` and `ext-imagick` are listed as `suggest` entries. At least one must be present at runtime.
* Test suite mirrors the GD test files (`ImagickTest`, `ImagickOperationsTest`, `ImagickOutputTest`, `ImagickAdvancedTest`, `ImagickPluginTest`, `ImagickRemoteImageTest`, `ImagickFormatCoverageTest`, `ImagickLoadTest`). Tests skip cleanly when ext-imagick is missing.
* New `composer test:gd` and `composer test:imagick` scripts.

**Breaking changes:**

* `Watermark::__construct()` now type-hints `GD|Imagick` for `$wm` instead of accepting only `GD`. Pass a `\PHPThumb\GD` (or `\PHPThumb\Imagick`) instance, not a raw file path or `\GdImage`.
* `\PHPThumb\Imagick` does **not** support the GD-style `STRING` format (loading from raw bytes). Use the GD backend or write the bytes to a temp file.
* Several GD-only options (`interlace`, `alphaMaskColor`, `preserveAlpha`, `preserveTransparency`, `transparencyMaskColor`) are no-ops on the Imagick backend. See [[Configuration]].

**Upgrade notes:**

Existing code that uses `\PHPThumb\GD` exclusively will continue to work unchanged. To opt into the Imagick backend, change `\PHPThumb\GD` to `\PHPThumb\Imagick` at the instantiation site and ensure `ext-imagick` is loaded.

***

# History & Origins

The landscape of PHP image manipulation is defined by two distinct lineages that share a similar name but serve different architectural purposes. Understanding this split clarifies why two separate packages exist on Packagist today: phpThumb (James Heinrich) and PHPThumb (phpthumb).

## The Two Lineages

### 1. The Original `phpThumb` (James Heinrich)
*   **Origin:** Created by **James Heinrich** circa **2003–2004**.
*   **Nature:** A procedural script (`phpThumb.php`) designed primarily for **on-the-fly resizing via URL parameters** (e.g., `phpThumb.php?src=image.jpg&w=100`). It functions as a standalone engine often called directly by the web server.
*   **Versioning:** Follows a continuous linear progression (1.x → 1.7.x → 1.9.x).
*   **Modern Status:** Still actively maintained today as [`james-heinrich/phpthumb`](https://packagist.org/packages/james-heinrich/phpthumb) on Packagist.

### 2. The `PHPThumb` Library (The TimThumb Evolution)
*   **Origin (2007–2008):** The code originated internally at **Category4 Media**, written by **Tim McDaniels** and **Darren Hoyt**. It was built as a lightweight, streamlined alternative to James Heinrich's script, specifically to handle dynamic thumbnails for the *Mimbo Pro* WordPress theme. Originally named **TimThumb**, it was open-sourced on Google Code in 2009.
*   **The Fork & Rebranding (2009):** Recognizing the potential for a broader application beyond WordPress, the user **masterexploder** forked the TimThumb codebase. The goal was to refactor the procedural script into a formal **PHP 5.3+ Object-Oriented Library**.
    *   **The Reset:** To signify this architectural shift from a simple script to a robust library, versioning was reset to **1.0-pre** on January 2, 2009.
*   **Modern Status:** Evolved into a general-purpose image manipulation library used programmatically (`$thumb = new PHPThumb()`), distinct from the URL-based execution of its ancestors. Available as [`phpthumb/phpthumb`](https://packagist.org/packages/phpthumb/phpthumb) (and various forks) on Packagist.

## Summary of Evolution

| Era | Project Name | Key Developer | Architecture | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **2003–2004** | `phpThumb` | James Heinrich | Procedural Script | General purpose, URL-based resizing. |
| **2007–2008** | `TimThumb` | Tim McDaniels | Procedural Script | Lightweight, WordPress-specific resizing. |
| **2009** | `PHPThumb` | masterexploder | **OOP Library** | Refactored TimThumb into a modern PHP 5.3+ library. |
| **2010–Present** | `PHPThumb` | Community | **OOP Library** | Standard for programmatic image manipulation in PHP apps. |
| **2024–Present** | `PHPThumb` | Community | **OOP Library, dual backend** | Added Imagick backend alongside GD, sharing a unified fluent API. |