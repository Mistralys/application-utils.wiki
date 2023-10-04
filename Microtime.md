`Microtime` is an extension of the regular `DateTime` class, which adds microseconds support. It also adds a number of utility methods that the vanilla class lacks.

## Usage

The `Microtime` class is meant as a drop-in replacement of the `DateTime` class, and since it extends the former, will work even in `instanceof DateTime` calls.

To create a new instance, there are some handy factory methods:

### From the current time

This creates a microtime instance for the current time at execution.
It allows specifying a time zone, and defaults to the global default
time zone on the server.

```php
use AppUtils;

$micro = Microtime::createNow();
```

This is functionally identical to doing this:

```php
$micro = new Microtime();
```

However, it has better performance, as it bypasses a number of checks
that the constructor uses.

### From a date string

Date strings are parsed just like `DateTime` does. To profit from the microseconds,
specify them like this for example:

```php
use AppUtils;

$date = Microtime::createFromString('2021-10-22 19:08:22.111111');
```

### From an existing `DateTime` instance

```php
use AppUtils;

$vanilla = new DateTime();
$micro = Microtime::createFromDate($vanilla);
```

### From an existing `Microtime` instance

This will create a copy of an existing Microtime instance, which
inherits the exact time as well as the time zone.

```php
use AppUtils;

$first = Microtime::createNow();
$copy = Microtime::fromMicrotime($first);
```

## Date format character constants

The `DateFormatChars` class contains constants for all available date formatting characters, as listed in the [offical DateTime documentation](https://www.php.net/manual/en/datetime.format.php). They are named to easily find the needed format, and include complete documentation for each.

The constant names include suffixes to qualify the kind of numeric value returned:

* `_LZ` with leading zeros
* `_ZB` zero-based number

Some formats can combine both, for example: `DateFormatChars::TIME_24_ZB_LZ`. This is the 24-based hour, zero-based, with leading zeros.

Examples:

```php
use AppUtils;
use AppUtils\Microtime\DateFormatChars;

$micro = Microtime::createNow();

$month = $micro->format(DateFormatChars::MONTH_NAME_LONG);
$hour = $micro->format(DateFormatChars::TIME_12_LZ);
```

## Time Zone handling

### Using `T` in dates

In general, Microtime will behave exactly like PHP's vanilla `DateTime` class.
The compatibility with ISO8601 formatted dates triggers an additional time zone 
handling layer. This is done automatically if the date contains the `T` character. 

Example ISO8601 date strings:

```
2023-10-01T11:45:00.001863219 (UTC)
2023-10-01T11:45:00.001863219Z (UTC)
2023-10-01T11:45:00.001863219+02:00 (e.g. Europe/Paris)
```

### Time Zone information

In addition to the existing method `DateTime::getTimezone()`, Microtime offers
the `getTimezoneInfo()` method. This has a few more useful features to access
the time zone's offset values.

This example will print all the available time zone information:

```php
use AppUtils\Microtime;

$microtime = new Microtime('2023-10-01T11:45:00.001863219+02:00');
$info = $microtime->getTimezoneInfo();

print_r($info->toArray());
```

Output:

```
array(
   [name] => Europe/Helsinki
   [value] => 7200
   [hours] => 2
   [minutes] => 0
   [seconds] => 7200
   [sign] => +
   [negative] => 
)
```

### Time Zone names

Because there can be many time zone names within the same time 
offset, the detected name will possibly not be the expected one.
For example, the time offset `+02:00` matches `Europe/Paris`,
`Europe/Berlin`, `Europe/Helsinki` and more. For some reason,
`+02:00` will return `Europe/Helsinki` per default.

This is normal though, and cannot be changed. It is not that important,
either: the time offset itself is the most relevant for the date.

### Reliable names

It is possible to work with reliable, persistent time zone names
using the Microtime classes. The `NamedTimeZoneInfo` class exists
specifically for this use case.

An instance of a named time zone can be created like this:

```php
use AppUtils\Microtime\TimeZones\TimeZoneInfo;

$zone = TimeZoneInfo::createFromName('Europe/Paris');

// Outputs "+02:00"
echo $zone->toOffsetString();

// Outputs "Europe/Paris"
echo $zone->getName();
```

Such an instance will always retain the name it was created with.
It is not possible to persist this information in a date string,
however, as the ISO8601 format does not allow using the time zone
name instead of the time offset.