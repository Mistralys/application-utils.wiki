The `NumberInfo` class is a handy tool to work with numeric values in HTML and CSS: it handles the most common units, and allows numeric operations like adding and subtracting values.

## Usage

The easiest way is to use the `parseNumber()` function:

```php
use function AppUtils\parseNumber;

$number = parseNumber('14px');

echo $number->getUnits();
```

This will output the following:

```
px
```