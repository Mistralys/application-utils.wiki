`Microtime` is an extension of the regular `DateTime` class, which adds microseconds support. It also adds a number of utility methods that the vanilla class lacks.

## Usage

The `Microtime` class is meant as a drop-in replacement of the `DateTime` class, and since it extends the former, will work even in `instanceof DateTime` calls.

To create a new instance, there are some handy factory methods:

### From a date string

Date strings are parsed just like `DateTime` does. To profit from the microseconds,
specify them like this for example:

```php
use AppUtils;

$date = Microtime::createFromString('2021-10-22 19:08:22.111111');
```

### From a `DateTime` instance

```php
use AppUtils;

$vanilla = new DateTime();
$micro = Microtime::createFromDate($vanilla);
```

### From a `Microtime` instance

This will create a copy of an existing Microtime instance, which
inherits the exact time as well as the time zone.

```php
use AppUtils;

$first = Microtime::createNow();
$copy = Microtime::fromMicrotime($first);
```
