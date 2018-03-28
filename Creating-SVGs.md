**Prerequisite: [[Setup]]**

## Basic Construction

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



## Editing the Document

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



## Outputting the SVG Markup

All instances of `SVGImage` are directly convertible to `string`. This means you can write `echo $image` to send the generated markup in your response.

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use SVG\SVGImage;

$image = new SVGImage(100, 100);

header('Content-Type: image/svg+xml');
echo $image;
```

The above code yields the following (roughly):

```xml
<?xml version="1.0" encoding="utf-8"?>
<svg width="100" height="100"
    xmlns="http://www.w3.org/2000/svg"
    xmlns:xlink="http://www.w3.org/1999/xlink">
</svg>
```

Alternatively, you can use `$image->toXMLString()`, which is equivalent.

### Saving to a File

```php
file_put_contents('my-image.svg', $image->toXMLString());
```

### Excluding the Leading XML Tag

If you do not want `<?xml version="1.0" encoding="utf-8"?>` at the output start, pass `false` as a parameter:

```php
echo $image->toXMLString(false);
```