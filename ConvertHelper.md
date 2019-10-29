As the name implies, this class is used mainly for converting data of all kinds. However, it also has a number of useful utility functions. 

## Configuration

The ConvertHelper class is entirely static. It does not require any configuration.

## Methods overview

### String conversion methods

- string2array: Splits a string into a characters array, unicode safe.
- string2attributeJS: Escapes a string to be inserted into a JavaScript statement in an HTML tag.
- string2bool: Converts a boolean string representation to a boolean value (yes/no/true/false...).
- string2bytes: Counts the amount of bytes a string uses, unicode safe.
- string2hash: Converts a string to a hash string (MD5).
- string2shortHash(): Converts a string to a shorter hash (CRC32).
- string2utf8: Converts any string to valid UTF-8.

### Date and time methods

- date2dayName: Converts a DateTime object to a localized day name.
- date2listLabel: Converts a DateTime object to a human readable string.
- date2timestamp: Converts a DateTime object to a timestamp.
- duration2string: Converts a timespan between two dates into a human readable string.
- getDayNames: Returns a list of localized day names  (long or short).
- getDayNamesInvariant: Retrieves a list of english day names.
- interval2string: Converts a DateInterval object to a human readable string.
- interval2total: Calculates the total amount of days, hours, minutes or seconds in a DateInterval.
- time2string: Converts seconds into a human readable duration string.
- timestamp2date: Converts a timestamp to a DateTime object.

