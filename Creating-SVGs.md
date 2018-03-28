**Prerequisite: [[Setup]]**

## Creating the Image

To create an SVG, you need to instantiate `SVG\SVGImage`, like so:

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use SVG\SVGImage;

// image with 100x100 viewport
$image = new SVGImage(100, 100);
```

### Attributes

The `SVGImage` constructor accepts a few arguments:

* the viewport width (`<svg width="..."`)
* the viewport height (`<svg height="..."`)
* (optional) an associative array of non-standard namespaces

Namespaces would be set like this:

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use SVG\SVGImage;

// image with 100x100 viewport and custom namespaces
$image = new SVGImage(100, 100, array(
    'inkscape' => 'http://www.inkscape.org/namespaces/inkscape',
));
```

## Next Steps

* [[Editing the Document]]
* [[Outputting SVG Markup]]