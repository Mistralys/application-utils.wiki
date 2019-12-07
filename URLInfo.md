This class is meant to replace PHP's native `parse_url` function. It still uses this function internally, but fixes a number of issues that are hard to catch, and offers an object oriented way to access the information.

## Fixes & enhancements of PHP's parse_url behavior

* **Unicode bug:** depending on the selected locale, unicode characters in an URL are replaced by underscores. The class circumvents the issue by temporarily selecting a locale that supports unicode.
* **Dots in parameter names:** the class uses a custom implementation to parse the URL's query string, to circumvent the limitation of not being able to use dots in parameter names.
* **Sanitizing**: common user input mistakes are corrected, like removing control characters (from copy & pasting), cleaning whitespace and co.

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

The URLInfo methods open up a lot more possibilities beyond accessing it as an array.

### Getter methods

Beyond the getters for all URL parts (for ex. `getHost`, `getPath`...), some extended functionality includes the following:

* **getNormalized**: Get a clean URL with parameters ordered alphabetically
* **getHash**: Get a unique hash for the URL
* **getHighlighted**: Get a syntax highlighted version of the URL
* **getParams**: Get an associative array of query parameters in the URL
