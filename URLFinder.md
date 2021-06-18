The `ConvedrtHelper_URLFinder` class can detect URLs and Email addresses in a string.

## Usage example

```php
use AppUtils\ConvertHelper;

$subject = 'Lorem ipsum dolor https://mistralys.com tempor incididunt ut labore https://github.com ullamco laboris.';

$urls = ConvertHelper::createURLFinder($subject)->getURLs();
```

This will return the following array, in the order the URLs are found:

```php
array(
    'https://github.com',
    'https://mistralys.com'
);
```

> NOTE: Duplicate URLs are trimmed. 

## Sorting results

The resulting list can be sorted alphabetically by calling `enableSorting()`:

```php
use AppUtils\ConvertHelper;

$subject = 'Lorem ipsum dolor https://mistralys.com tempor incididunt ut labore https://github.com ullamco laboris.';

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

## Automatically parse URLs

Use the method `getInfos()` to retrieve [URLInfo](https://github.com/Mistralys/application-utils/wiki/URLInfo) 
instances instead of strings. This allows direct access to information on the URLs.
