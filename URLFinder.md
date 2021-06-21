The `ConvertHelper_URLFinder` class can detect URLs and Email addresses in a string.

## Usage example

```php
use AppUtils\ConvertHelper;

$subject = 'Lorem ipsum dolor https://mistralys.com tempor incididunt https://github.com ullamco laboris.';

$urls = ConvertHelper::createURLFinder($subject)->getURLs();
```

This will return the following array, in the order the URLs are found:

```php
array(
    'https://mistralys.com',
    'https://github.com'
);
```

> NOTE: Duplicate URLs are trimmed. 

## Sorting results

The resulting list can be sorted alphabetically by calling `enableSorting()`:

```php
use AppUtils\ConvertHelper;

$subject = 'Lorem ipsum dolor https://mistralys.com tempor incididunt https://github.com ullamco laboris.';

$urls = ConvertHelper::createURLFinder($subject)
  ->enableSorting()
  ->getURLs();
```

This will return the following array, sorted alphabetically:

```php
array(
    'https://github.com',
    'https://mistralys.com'
);
```

## Including relative paths in HTML documents

When finding URLs in HTML documents, its is also possible to extract all relative URLs from known tag attributes like `href` and `src`, by enabling the feature with `enableHTMLAttributes()`:

```php
use AppUtils\ConvertHelper;

$html = 
'<html>'.
  '<head>'.
    '<script src="libraries/js/site.js"></script>'.
    '<link href="libraries/css/layout.css">'.
  '</head>'.
  '<body>'.
    '<a href="https://github.com">GitHub</a>'.
  '</body>'.
'</html>';

$urls = ConvertHelper::createURLFinder($html)
  ->enableHTMLAttributes()
  ->getURLs();
```

This will extract the following URLs from the document:

```
libraries/js/site.js
libraries/css/layout.css
https://github.com
```

## Automatically parse URLs

Use the method `getInfos()` to retrieve [URLInfo](https://github.com/Mistralys/application-utils/wiki/URLInfo) 
instances instead of strings. This allows direct access to information on the URLs.
