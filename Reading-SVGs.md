**Prerequisite: [[Setup]]**

## Obtaining the Image

### Loading from a String

Use the static `SVGImage::fromString` method:

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use SVG\SVGImage;

$svg  = '<svg width="100" height="100">';
$svg .= '<rect width="50" height="50" fill="#00F" />';
$svg .= '</svg>';

$image = SVGImage::fromString($svg);
```

### Loading from a File

Use the static `SVGImage::fromFile` method:

```php
$image = SVGImage::fromFile('path/to/file.svg');
```

### Constructing a New Image

See [[Creating SVGs]].

## Next Steps

See [[Editing the Document]].