# Tests

PHP Thumb ships with two parallel test suites that mirror each other: one for the GD backend, one for the Imagick backend. Imagick tests are skipped automatically on environments that don't have `ext-imagick` loaded, so a single `phpunit` invocation works on either setup.

## Test Layout

All tests live under `tests/PHPThumb/Tests/`:

```
tests/
└── PHPThumb/Tests/
    ├── PHPThumbTest.php                  # abstract PHPThumb base class
    ├── QualityPresetTest.php             # quality presets (backend-agnostic)
    ├── RawBytesTest.php                  # loading an image from raw bytes
    │
    ├── GDTest.php                        # GD constructor + format loading (5 formats)
    ├── GDLoadTest.php                    # GD load path, options, format/filename setters, remote-image flag
    ├── GDOperationsTest.php              # resize / adaptive-resize* / crop / rotate / pad / options
    ├── GDOutputTest.php                  # save() round-trip, getImageAsString(), quality, magic bytes
    ├── GDPluginTest.php                  # plugin dispatch via show(), execution order, in-plugin mutations
    ├── GDQualityPresetTest.php           # setQualityPreset() + the per-format quality options
    ├── GDOptionsTest.php                 # default options include sharpenAmount / textFont / textDefaultSize
    ├── GDFlipTest.php                    # flip() — directions, aliases, default, pixel invariants
    ├── GDGammaTest.php                   # gamma() + sharpen() — including sharpen-divisor regression tests
    ├── GDAutoOrientTest.php              # autoOrient() — graceful no-op, PNG-skip, chainable, idempotent
    ├── GDBorderTest.php                  # border() — dimensions, color formats, color at corners, chainable
    ├── GDRoundedCornersTest.php          # roundedCorners() — transparency, anti-aliasing, fill mode, clamping
    ├── GDVignetteTest.php                # Vignette plugin — falloff, radius/amount, colour, alpha preservation
    ├── GDTextTest.php                    # text() — positions, color formats, shadow, stroke, background, multiline
    ├── GDFiltersTest.php                 # grayscale/brightness/contrast/blur/pixelate/edgeDetect/emboss/smooth
    │
    ├── ImagickTest.php                   # Imagick constructor + format loading (5 formats)
    ├── ImagickLoadTest.php               # Imagick load path, options, setters, remote-image flag
    ├── ImagickOperationsTest.php         # resize / adaptive-resize* / crop / rotate / pad / options
    ├── ImagickOutputTest.php             # save() round-trip, getImageAsString(), quality, magic bytes
    ├── ImagickPluginTest.php             # plugin dispatch via show(), execution order, in-plugin mutations
    ├── ImagickRemoteImageTest.php        # live URL fetching (gated on RUN_NETWORK_TESTS)
    ├── ImagickFormatCoverageTest.php     # BMP / HEIC / JXL / TIFF coverage with graceful skip
    ├── ImagickQualityPresetTest.php      # setQualityPreset() + the per-format quality options
    ├── ImagickOptionsTest.php            # default options include sharpenAmount / textFont / textDefaultSize
    ├── ImagickFlipTest.php               # flip() — directions, aliases, default, pixel invariants
    ├── ImagickGammaTest.php              # gamma() + sharpen() — including edge-pixel changes
    ├── ImagickAutoOrientTest.php         # autoOrient() — graceful no-op, EXIF fixture, chainable, idempotent
    ├── ImagickBorderTest.php             # border() — dimensions, color formats, quantum-depth tolerance
    ├── ImagickRoundedCornersTest.php     # roundedCorners() — transparency, anti-aliasing, fill mode, clamping
    ├── ImagickVignetteTest.php           # Vignette plugin — falloff, radius/amount, colour, alpha, cross-backend parity
    ├── ImagickTextTest.php               # text() — positions, color formats, shadow, stroke, background, multiline
    └── ImagickFiltersTest.php            # grayscale/brightness/contrast/blur/pixelate/edgeDetect/emboss/smooth
```

**Total: 35 test files** (15 GD + 17 Imagick + 3 backend-agnostic), covering 561 tests across both backends.

## Running the Suite

Via Composer scripts (provided in `composer.json`):

```bash
# Run everything (GD + Imagick, with skips on the absent backend)
composer test

# Just the GD tests
composer test:gd

# Just the Imagick tests
composer test:imagick
```

Or directly through PHPUnit:

```bash
./vendor/bin/phpunit
./vendor/bin/phpunit --testsuite=GD
./vendor/bin/phpunit --testsuite=Imagick
```

To filter to a specific feature group:

```bash
./vendor/bin/phpunit --filter Sharpen   # all sharpen tests across both backends
./vendor/bin/phpunit --filter Border     # all border tests
./vendor/bin/phpunit --filter RoundedCorners  # all roundedCorners() tests
./vendor/bin/phpunit --filter Vignette   # all Vignette plugin tests
./vendor/bin/phpunit --filter Text       # all text() tests
```

## Skip Semantics

The Imagick test files all begin with the same guard:

```php
protected function setUp(): void
{
    if (!extension_loaded('imagick'))
    {
        $this->markTestSkipped('ext-imagick is not available');
    }
    // ...
}
```

This means running the full suite on a host without Imagick is harmless — the Imagick tests are reported as skipped, not failed.

Four additional skip patterns appear in the suite:

* **`ImagickFormatCoverageTest`** — skips individual tests when `tests/resources/test.bmp`, `test.heic`, or `test.tiff` is absent. Drop real fixtures into `tests/resources/` to enable them.
* **Remote-image tests** (`ImagickRemoteImageTest`, `ImagickLoadTest::testLoadExternalImage`, `ImagickLoadTest::testIsRemoteImage`, `GDLoadTest::testLoadExternalImage`) — gated behind the `RUN_NETWORK_TESTS` environment variable:
    ```bash
    RUN_NETWORK_TESTS=1 ./vendor/bin/phpunit
    ```
* **`autoOrient` rotation tests** (`GDAutoOrientTest::testAutoOrientRotatesExifSix`, `ImagickAutoOrientTest::testAutoOrientRotatesExifSix`) — skip if the `exif_orientation.jpg` fixture exists but lacks the `Orientation = 6` EXIF tag. Regenerate the fixture with `tests/resources/generate_exif_fixture.php` (requires `ext-imagick` or `exiftool`) to enable them.
* **Cross-backend parity test** (`ImagickVignetteTest::testVignetteProducesIdenticalPixelsOnBothBackends`) — skips if `ext-gd` is not available, since it compares the two backends against each other.
* **TTF-dependent text tests** (`testTextWithTtfRenders`, `testTextShadow`, `testTextStroke` on both backends) — skip if no TTF font is found at any of the standard system paths (`/usr/share/fonts/truetype/dejavu/`, `/Library/Fonts/`, `C:\Windows\Fonts\`). Install `fonts-dejavu` on Debian/Ubuntu to enable them.

## Per-File Purpose

### `GDTest.php`

Verifies that the GD backend loads each of the standard fixture formats (`AVIF`, `GIF`, `JPEG`, `PNG`, `WEBP`) and reports the right format string. Also covers destructor cleanup and a WEBP round-trip via `adaptiveResize()` + `getImageAsString()` + `save()`.

### `GDLoadTest.php`

*Renamed from `LoadTest.php` in 2.5.0* to match the `ImagickLoadTest.php` convention.

Exercises the abstract `PHPThumb` base class through GD: getter output for `getCurrentDimensions()`, `getOptions()`, `getFormat()`, `getFileName()`; the matching setters; URL loading (sets `getIsRemoteImage()` to `true`); and the `InvalidArgumentException` thrown for missing files. The remote-image test is gated on `RUN_NETWORK_TESTS=1` and uses the project's own GitHub-hosted `test.jpg` fixture (the previous Gravatar URL has been retired upstream).

### `GDOptionsTest.php`

Single test verifying that the new 2.5.0 default-option keys exist with the expected values:

```php
$opts = $this->thumb->getOptions();
self::assertSame(50,  $opts['sharpenAmount']);
self::assertSame(12,  $opts['textDefaultSize']);
self::assertNull(    $opts['textFont']);
```

### `GDFlipTest.php`

Eight tests covering all three flip directions (`horizontal` / `vertical` / `both`) and their aliases (`h` / `v` / `hv` / `lr` / `tb`). Includes pixel-invariants — samples symmetric pixels around the centerline before/after the flip and asserts they swap — which catches any off-by-one bug in the symmetric sampling logic.

### `GDGammaTest.php`

Five tests for `gamma()` plus nine tests for `sharpen()`. The sharpen coverage includes five **regression tests** introduced in 2.5.1:

- `testSharpenDoesNotDarkenFlatRegions` — synthesizes a uniform-color image and asserts that `sharpen(50)` leaves the center pixel unchanged. This would catch the pre-2.5.1 bug where the convolution divisor was wrong, causing flat regions to be uniformly scaled by `(c - 8) / c` (turning white into ~85-gray).
- `testSharpenFlatRegionsAtEveryAmount` — parametric over `{10, 25, 50, 75, 100}`. Pins the invariant that *all* amounts in the valid range preserve flat regions.
- `testSharpenDoesNotProduceZeroDivisor` — guards against a regression of the edge case where the divisor rounded to zero at small amounts (PHP 8's implicit division-by-zero would otherwise trigger a warning that fails the suite under strict mode).
- `testSharpenZeroIsNoOp` — pins the documented no-op behavior at `amount = 0`.
- `testSharpenStillSharpensEdges` — uses a synthetic two-tone image with mid-tone values (200, 100) and asserts that the kernel still sharpens the boundary column. (Note: pure `(255, 0)` fixture values are unsuitable here because they saturate the convolution at both sides, producing no visible change — the test deliberately uses mid-tones.)

### `GDAutoOrientTest.php`

Six tests. The rotation test (`testAutoOrientRotatesExifSix`) requires the `tests/resources/exif_orientation.jpg` fixture with `Orientation = 6` EXIF tag; it skips if the fixture is missing or lacks the tag. The other tests exercise graceful no-op behavior (no EXIF, non-JPEG source, orientation already correct) and chainability / idempotency.

### `GDBorderTest.php`

13 tests covering dimension growth, color verification at all four corners, color format acceptance (hex with/without `#`, shorthand hex, RGB array, RGBA array), chainability, validation errors (negative thickness, malformed hex, wrong-shape array), and zero-thickness as a no-op.

### `GDRoundedCornersTest.php`

18 tests for `roundedCorners()`. Covers the return type, dimension invariance, all four extreme corners becoming fully transparent, the centre pixel being left untouched, and the fill mode painting the corners with the exact fill colour while keeping them opaque.

Two tests pin the **anti-aliasing** rather than just asserting "something changed": at `radius = 20` the pixels at `(14,0)`, `(15,0)` and `(18,0)` must have exactly the alpha values the analytic coverage predicts (`97`, `65` and `7` in GD's 7-bit scale, where 0 is opaque and 127 is transparent). That pins the shape of the arc, not just its presence.

`testRoundedCornersSavesATransparentPng` is a **regression test**: the alpha channel only reaches the output file when `imagesavealpha()` is enabled, and the save path does not enable it on its own — without the fix the corners silently turned opaque again on the way out. `testRoundedCornersPromotesPaletteImagesToTrueColor` covers the GIF fixture, which has to be promoted from a palette before it can carry a per-pixel alpha.

### `GDVignetteTest.php`

27 tests for the `Vignette` plugin. Because plugins run at output time, every behavioural test renders the image first (`show()` inside an output buffer) and then inspects the working image.

Covers the dispatch (the plugin returns the instance, and an unsupported backend raises an `InvalidArgumentException`), dimension invariance, the centre being left untouched, and the four corners being darkened to the exact values the analytic falloff predicts for the `test.png` fixture.

The `$amount` and `$radius` parameters are tested as **relationships** rather than as hardcoded numbers: a stronger `$amount` has to keep a smaller share of the original brightness, and a smaller `$radius` has to darken the edge midpoint more. A radius of `100` must leave the edge midpoints completely untouched.

The alpha handling gets its own group of three tests, on a PNG built in memory with a fully transparent, a semi-transparent and an opaque area. The vignette must **never** change an alpha value, must leave fully transparent pixels alone down to the last colour channel, and must still darken semi-transparent pixels.

Also covered: the colour formats (hex, shorthand hex, RGB array), the circle shape, the promotion of a palette GIF to true colour, the validation errors, and the fact that the falloff is calculated from the dimensions of the **resized** image rather than the source.

### `GDTextTest.php`

17 tests with a 21-row `positionProvider` data set covering all position keywords (`top-left` / `top-right` / `top` / `top-center` / `bottom-left` / `bottom-right` / `bottom` / `bottom-center` / `left` / `right` / `center-left` / `center-right` / `center` / `northwest` / `northeast` / `southwest` / `southeast` / `north` / `south` / `west` / `east`). Covers built-in-font fallback, TTF rendering, color formats, shadow / stroke / background options, multi-line text (`"\n"`), and chainability. TTF-dependent tests skip when no system font is found.

### `GDFiltersTest.php`

~22 tests for the eight chainable filter wrappers (`grayscale()`, `brightness()`, `contrast()`, `blur()`, `pixelate()`, `edgeDetect()`, `emboss()`, `smooth()`), each with at least one "changes pixels" assertion and one "preserves dimensions" assertion. The contrast test was rewritten in 2.5.1 to avoid pinning a specific direction-of-change (which depends on the libgd version): it now asserts `contrast(N)` modifies pixels and `contrast(0)` is a no-op, without claiming the formula direction is portable.

### `ImagickTest.php`

Direct Imagick counterpart of `GDTest.php`. Same five fixtures, same destructor test, same WEBP round-trip. The JPEG fixture asserts `'JPEG'` (not `'JPG'`) because Imagick normalizes internally. The WEBP round-trip test was made fixture-size-independent in 2.5.1 — it downscales to half the source dimensions rather than hardcoding `200×200`, which is more robust when the fixture size changes.

### `ImagickLoadTest.php`

Direct Imagick counterpart of `GDLoadTest.php`. Key differences from the GD version:

- The defaults array returned by `getOptions()` includes `avifQuality` and `webpQuality`, which the GD defaults omit.
- `getFormat()` returns `'JPEG'` for the JPG fixture (Imagick normalizes).
- Adds a `testIsRemoteImage()` that exercises both URL and file-path branches (the URL branch is gated on `RUN_NETWORK_TESTS=1`).

### `ImagickOperationsTest.php`

The core manipulation coverage: `resize`, `resizePercent`, `adaptiveResize` (with data providers for square / landscape / portrait / width-only / height-only), `adaptiveResizeQuadrant` (with all five quadrants, validating the documented "T/B on landscape routes through C" behavior), `adaptiveResizePercent`, `crop`, `cropFromCenter`, `rotateImage` (CW/CCW), `rotateImageNDegrees`, `pad` (default color, no-op size match, custom color), `setOptions`, and `resizeUp` on/off.

Uses `#[DataProvider]` attributes (PHPUnit 11+ syntax — the `@dataProvider` doc-comment is deprecated and will be removed in PHPUnit 12). Uses `assertEquals` (loose) instead of `assertSame` (strict) on dimensions because `calcImageSize()` returns floats in PHP 8.0+, and Imagick's `thumbnailImage()` can round to even pixel boundaries on some builds (e.g., `100×75` from `calcImageSize` may end up as `100×74` on disk).

### `ImagickOutputTest.php`

Round-trips through `save()` for JPEG, PNG, WEBP, and GIF. Verifies via `getimagesize()` that each saved file has the correct `IMAGETYPE_*` magic-number constant. Also covers:

- `getImageAsString()` returns the right JPEG magic bytes (`\xFF\xD8\xFF`).
- `jpegQuality` option propagates to the encoded output.
- `save()` re-loads with the same format string.
- Saving to a non-existent directory throws `RuntimeException`.

### `ImagickPluginTest.php`

Confirms that plugins passed to the constructor are invoked in order by `show()`, that in-plugin mutations to the working image are visible afterward, and that the `headers_sent()` path is exercised. Uses anonymous classes implementing `PluginInterface` to keep the test self-contained.

### `ImagickRemoteImageTest.php`

Gated behind `RUN_NETWORK_TESTS=1`. Fetches a remote JPEG and verifies `getIsRemoteImage()` plus resize behavior. CI environments without internet access should leave the env var unset and rely on the skip.

### `ImagickFormatCoverageTest.php`

The three "extended format" tests (BMP, HEIC, JXL, TIFF) live here instead of `ImagickTest.php` so that running the suite without the extra fixtures doesn't generate false failures — each test skips individually if its fixture is absent. To enable, drop `test.bmp`, `test.heic`, and `test.tiff` into `tests/resources/`.

### `ImagickOptionsTest.php`, `ImagickFlipTest.php`, `ImagickGammaTest.php`, `ImagickAutoOrientTest.php`, `ImagickBorderTest.php`, `ImagickRoundedCornersTest.php`, `ImagickVignetteTest.php`, `ImagickTextTest.php`, `ImagickFiltersTest.php`

Direct Imagick counterparts of the nine `GD*Advanced*` split files. All the same per-feature coverage, with Imagick-specific adjustments:

- **Pixel reads** use `getImagePixelColor($x, $y)->getColor()` instead of `imagecolorat()`.
- **Quantum-depth tolerance** in `ImagickBorderTest::testBorderAcceptsHexShort` — the test asserts `R == G == B` (i.e., the pixel is white) rather than hardcoded `0xFF00` values, because Imagick can return either 8-bit or 16-bit RGB depending on the build's Quantum depth.
- **Sharpen changes-pixels test** samples a sparse 50-pixel grid and asserts *some* pixel changed (vs. GD's single-pixel assertion). This is because `Imagick::sharpenImage()` is a Gaussian filter rather than a high-pass convolution — on natural photos with smooth gradients, the change at any single pixel can fall below 8-bit quantum, so the test must check a region.
- **`ImagickRoundedCornersTest`** reads pixels through `exportImagePixels(..., 'RGBA', PIXEL_CHAR)` rather than `getImagePixelColor()`, because the latter reports the alpha of a fully transparent pixel as `0.0` on some builds. The same anti-aliasing values are asserted as on GD, but in Imagick's 8-bit scale (`61`, `124` and `240`, where 255 is opaque). It also asserts that a JPEG source — which has no alpha channel to begin with — gets one added by the call.
- **`ImagickVignetteTest`** reads pixels through `exportImagePixels()` for the same reason, and builds its transparent fixture with Imagick rather than GD so that the file does not depend on `ext-gd`. It also carries the **cross-backend parity test**: both backends are run over the same source with the same settings, and every one of the 187,500 pixels has to match exactly. The plugin runs the same analytic falloff on 8-bit values on both backends, so this is a real equality check rather than a tolerance check.

## Convention for New Tests

If you add a new manipulation method, the convention is:

1. **Add tests under both backends** — one file per feature, not one monolithic file. Pick a name from `{Flip, Gamma, Sharpen, AutoOrient, Border, RoundedCorners, Vignette, Text, Filters, Options}Test.php` and place it next to the other backend's counterpart. Both should have the same `markTestSkipped` guard at the top of `setUp()` for Imagick.
2. **Use `#[DataProvider]` attributes**, not `@dataProvider` doc-comments (PHPUnit 11 deprecation; required in 12).
3. **Use `assertEquals` (loose) on float-returning dimension calculations**, not `assertSame` (strict).
4. **Skip tests that require fixtures you can't ship** — drop the test into the right `*Format*` or `*Coverage*` file (e.g., HEIC/BMP/JXL/TIFF) rather than failing the suite.
5. **Gated network access goes through `RUN_NETWORK_TESTS=1`** — both for live URLs and for remote-image tests in the load paths.
6. **TTF-dependent tests use `markTestSkipped` when no font is found** — the standard pattern is in `GDTextTest::findSystemTtf()` / `ImagickTextTest::findSystemTtf()`.

For tests that intentionally exercise backend-specific behavior (e.g., Imagick-only formats), use one of the existing `*Format*` or `*Coverage*` files rather than mixing it into the operations suite.

## Suite Stability Notes

The suite is configured with PHPUnit 11's strict mode:

```xml
failOnWarning="true"
failOnRisky="true"
beStrictAboutOutputDuringTests="true"
beStrictAboutTestsThatDoNotTestAnything="true"
```

This means **PHP warnings during tests are failures**. Concretely:

- **Implicit float-to-int conversion** (PHP 8.5 deprecation) will fail the suite. Sample `(int)` casts in test code instead of relying on silent coercion.
- **Undefined array key warnings** will fail the suite. Use null-coalescing (`??`) when reading optional keys.
- **Division by zero** will fail the suite. Guard with `count($samples) === 0` checks before any division.

These strictures catch real bugs in both source and test code; the cost is that test helpers must be written carefully around PHP 8.5's tighter numeric semantics.