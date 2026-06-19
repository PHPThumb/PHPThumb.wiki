# Welcome

![original](https://github.com/PHPThumb/PHPThumb/blob/master/examples/images/PHPThumb_logo.webp)

This wiki is the end-user documentation for the **PHP Thumb** library — a lightweight, chainable image manipulation library for PHP 8.2+.

PHP Thumb ships with **two interchangeable backends** sharing an identical fluent API:

* **`PHPThumb\GD`** — built on the GD extension
* **`PHPThumb\Imagick`** — built on the PECL Imagick extension (ImageMagick)

Choose your backend at the `use` statement / `new` line and the rest of your code stays the same. Plugins, options, and method signatures are unified across both backends.

If you find the documentation unclear or incomplete, please open an issue or start a thread in [Discussions](https://github.com/PHPThumb/PHPThumb/discussions).

## Documentation

* [[Installation]]
* [[Getting Started]]
* [[Basic Usage]]
* [[Configuration]]
* [[Backends]] — choosing between GD and Imagick
* [[GD API]]
* [[Imagick API]]
* [[Tests]]
* [[Troubleshooting]]

## Plugins

* [[Plugins Home|Plugins]]
* [[Plugins - Reflection|Plugins - Reflection]]
* [[Plugins - Trim|Plugins - Trim]]
* [[Plugins - Watermark|Plugins - Watermark]]
* [[Plugin Development]]

## Developers

Want to contribute? Fork the repository and submit a pull request. Maintainers are also open to adding regular contributors — reach out via [Discussions](https://github.com/PHPThumb/PHPThumb/discussions).

## Release Notes

See the [[Release Notes]] page.