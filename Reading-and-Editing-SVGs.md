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

#### Accessing Children

```php
$childCount = $doc->countChildren();
// $childCount value: 1

// get the first child
$rect = $doc->getChild(0);
// $rect is an instance of SVGRect
```

#### Adding, Removing and Replacing Children

```php
// add a second child
$doc->addChild(new \SVG\Nodes\Shapes\SVGLine(0, 0, 10, 10));

// add another node between the first and the second
// (insert at index 1, moving the existing elements)
$g = new \SVG\Nodes\Structures\SVGGroup();
$doc->addChild($g, 1);

// remove the second child
// instead of the index, you could also pass $g
$doc->removeChild(1);

// replace the first child with $g
$doc->setChild(0, $g);
```

### Attributes

You can always access attributes via `getAttribute(name)`. Additionally, type-specific or very common attributes (like `width`, `height`, `x`, `y`, `r`, `d`, ...) have their own shortcut methods — but you should only use them if you are certain the node you're accessing is of a type that provides them.

```php
$w = $doc->getAttribute('width');
// or:
$w = $doc->getWidth();

$doc->setAttribute('width', '200px');
// or:
$doc->setWidth('200px');
```

### Styles

Styles are never treated like attributes. For example, assume the following node:

```xml
<circle x="10" y="10" r="5" style="fill: #red" stroke="blue" stroke-width="4" />
```

`x`, `y` and `r` are attributes and can be accessed through `getAttribute(name)` and `setAttribute(name, value)` (as well as through the shortcut methods).

Meanwhile, `fill`, `stroke` and `stroke-width` are not attributes. They have to be accessed through `getStyle(name)` and `setStyle(name, value)`.