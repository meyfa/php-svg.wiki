**Prerequisite: [[Setup]]**

## The Image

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

## The Document

**Main article: [[Reading and Editing SVGs]]**

To add different elements to the image, you need to access its document:

```php
$doc = $image->getDocument();
```

Then you can start adding shapes and other elements. The following example creates a solid blue square and a yellow circle outline:

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use SVG\SVGImage;
use SVG\Nodes\Shapes\SVGRect;
use SVG\Nodes\Shapes\SVGCircle;

// image with 100x100 viewport
$image = new SVGImage(100, 100);
$doc = $image->getDocument();

// blue 40x40 square at (0, 0)
$doc->addChild(
    (new SVGRect(0, 0, 40, 40))
        ->setStyle('fill', 'blue')
);

// circle with radius 20 and green border, center at (50, 50)
$doc->addChild(
    (new SVGCircle(50, 50, 20))
        ->setStyle('fill', 'none')
        ->setStyle('stroke', 'green')
        ->setStyle('stroke-width', '2px')
);
```

## Next Steps

See [[Outputting SVG Markup]].