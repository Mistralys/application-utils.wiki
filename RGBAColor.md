This utility class is used to hold information on an RGB based color, with optional opacity / alpha channel.

## Overview

### Supported color value ranges

- 8-Bit integer: `0`-`255` (Standard color values)
- 7-Bit integer: `0`-`127` (PHP GD style alpha channel)
- Float: `0.00`-`1.00` (CSS opacity)
- Percent: `0`-`100` (General purpose)

### Color components

- Red
- Green
- Blue
- Opacity
- Transparency (inverted opacity)

## Usage examples

### Creating from different formats

#### From a HEX string

```php
use AppUtils\RGBAColor\ColorFactory;

$red = ColorFactory::createFromHEX('CC0000');

// Shorthand syntax
$gray = ColorFactory::createFromHEX('CCC');

// With opacity
$overlay = ColorFactory::createFromHEX('00000066');
```

#### From individual channels

Each color is specified using a color channel instance, giving the most flexibility
in the type of value per channel.

In the following example, every color uses a different value:

```php
use AppUtils\RGBAColor\ColorFactory;
use AppUtils\RGBAColor\ColorChannel;

$white = ColorFactory::create(
    ColorChannel::eightBit(255),
    ColorChannel::sevenBit(127),
    ColorChannel::percent(100),
    ColorChannel::decimal(1)
);
```

### Comparing colors

#### Ignoring the opacity

The `match()` method compares two colors, ignoring the opacity. Two colors that have the same RGB values but different opacity values will be considered the same.

```php
use AppUtils;

$colorA = ColorFactory::createFromHEX('CCC');
$colorB = ColorFactory::createFromHEX('CCC');

if($colorA->matches($colorB))
{
    echo 'Colors match.';
}
else
{
    echo 'Colors do not match.';
}
```
Output:
```
Colors match.
```

#### With opacity

The `matchAlpha()` method compares two colors, including their opacity. To match, colors must both have the same RGB values and opacity value.

```php
use AppUtils;

$colorA = ColorFactory::createFromHEX('CCCCCCDD');
$colorB = ColorFactory::createFromHEX('CCCCCCEE');

if($colorA->matchesAlpha($colorB))
{
    echo 'Colors match.';
}
else
{
    echo 'Colors do not match.';
}
```
Output:
```
Colors do not match.
```



