## Requirements

* PHP version 5.3 or later
* GD extension for PHP (available on most installations) if you want to use the rasterization feature

## Installation

### Composer

Recommended: PHP-SVG should be installed via [Composer/Packagist](https://getcomposer.org/). Navigate to your project folder and run the following command:

```
composer require meyfa/php-svg
```

This adds a dependency to your `composer.json` file. If you haven't already, add the Composer require statement to the top of your PHP script, to autoload this dependency:

```php
<?php
require __DIR__ . '/vendor/autoload.php';
```

You may need to adjust the path if your script is located in another folder.

### Manual

If you aren't using Composer, PHP-SVG provides its own autoloader.

[Download](https://github.com/meyfa/php-svg/zipball/master) this repo, or the [latest release](https://github.com/meyfa/php-svg/releases), and put it somewhere in your project. Then do:

```php
<?php
require __DIR__.'/<path_where_you_put_it>/autoloader.php';
```

Due to the nature of autoloading, you can now use all of PHP-SVG's classes straight away, without having to require anything else.

## Next Steps

* [[Creating SVGs]]
* [[Reading SVGs]]