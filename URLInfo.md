This class is meant to replace PHP's native `parse_url` function. It still uses this function internally, but fixes a number of issues that are hard to catch, and offers an object oriented way to access the information.

## Fixes of PHP's parse_url behavior

* **Unicode bug:** depending on the selected locale, unicode characters in an URL are replaced by underscores. The class circumvents the issue by temporarily selecting a locale that supports unicode.
* **Dots in parameter names:** the class supports using dots in parameter names, as compared to using `parse_str` to parse the query string, which is not compatible with dots in parameter names.

## Basic usage

To parse an URL, you can use the global function `parseURL`. 

```php
// import the function to be able to call it without the prefix
use function AppUtils\parseURL;

// create an instance of the URLInfo class
$info = parseURL('http://www.foo.com');
```

You can then use this as an array, as a handy drop-in replacement of the original `parse_url` array, with the added benefit of not having to check if the target key exists.

```php
$host = $info['host'];
```
NOTE: The port number will have a value of `-1` if no port has been specified in the URL.

## Utility methods

The URLInfo methods open up a lot more possibilities beyond accessing it as an array as shown above.

