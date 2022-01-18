This utility class is used to hold information on an RGB based color, with optional alpha channel.

* auto-gen TOC:
{:toc}

## Usage

### Supported color value ranges

- 8-Bit integer: `0`-`255` (Standard color values)
- 7-Bit integer: `0`-`127` (PHP GD alpha channel)
- Float: `0.00`-`1.00` (CSS opacity)
- Percent: `0`-`100` (General purpose)

### Color components

- Red
- Green
- Blue
- Opacity
- Transparency (inverted opacity)


```php
use AppUtils;

$color = new RGBColor
```