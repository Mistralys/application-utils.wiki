Utility class used to store a list of CSS styles, with an easy-to-use chainable interface. Supports both inline styles and generating styles for style sheets.

## Quick start

```php
use AppUtils;

StyleCollection::create()
    ->style('display', 'block')
    ->style('width', '100%')
    ->display();
```

Will output:

```css
display:block;width:100%
```

## Usage

### Adding styles

### Removing styles

```php
$collection = StyleCollection::create();
```

### Adding styles from a string

### Working with NumberInfo

### !important flags

If a style value has an `!important` flag, it will be preserved. The flag can also be added using the third parameter of the style methods, to allow the use of non-string values:

```php
use AppUtils;

StyleCollection::create()
    ->style('display', 'block !important')
    ->styleNumber('font-size', parseNumber('1.1em'), true)
    ->display();
```

Will output:

```css
display:block !important;font-size:1.1em !important
```

> Note: If a value already contains an `!important` flag, setting the 
> important parameter to true will not cause a duplicate flag.

## Setting options


## Rendering for style sheets

