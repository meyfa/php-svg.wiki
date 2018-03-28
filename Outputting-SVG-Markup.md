**Prerequisites: [[Creating SVGs]], [[Editing the Document]]**

## Sending as a Response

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

## Saving to a File

```php
file_put_contents('my-image.svg', $image->toXMLString());
```

## Excluding the Leading XML Tag

If you do not want `<?xml version="1.0" encoding="utf-8"?>` at the output start, pass `false` as a parameter:

```php
echo $image->toXMLString(false);
```