**Prerequisite: [[Setup]]**

## Obtaining the Image

### Loading from a String

Use the static `SVGImage::fromString` method:

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use SVG\SVG;

$svg  = '<svg width="100" height="100">';
$svg .= '<rect width="50" height="50" fill="#00F" />';
$svg .= '</svg>';

$image = SVG::fromString($svg);
```

### Loading from a File

Use the static `SVG::fromFile` method:

```php
$image = SVG::fromFile('path/to/file.svg');
```

### Constructing a New Image

See [[Creating SVGs]].

## Next Steps

* [[Editing the Document]]