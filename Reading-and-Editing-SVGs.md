Reading and Editing SVGs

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



## Accessing the Document

Every SVG has a document node, which is its root node. You can access the document like this:

```php
$doc = $image->getDocument();
```

Assume for the following sections that you have loaded this markup:

```xml
<svg width="100" height="100">
    <rect width="50" height="50" fill="#00F" />
</svg>
```

### Child Nodes

Since `SVGDocumentFragment` (the document's class) inherits from `SVGNodeContainer`, it provides methods for accessing child nodes. This is useful to us because in the above sample you can clearly see that the root node (`<svg>`) contains a child node (`<rect>`).

#### Counting Children

```php
$childCount = $doc->countChildren();
// $childCount value: 1
```

#### Getting Children

```php
// get the first child
$rect = $doc->getChild(0);
// $rect is an instance of SVGRect
```