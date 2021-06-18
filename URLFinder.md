The `ConvedrtHelper_URLFinder` class can detect URLs and Email addresses in a string.

## Usage example

```php
use AppUtils\ConvertHelper;

$subject = 'Lorem ipsum dolor https://github.com tempor incididunt ut labore info@mistralys.com ullamco laboris.';

$all = ConvertHelper::createURLFinder($subject)
->includeEmails()
->getURLs();
```

This will return the following array:

```php
array(
    'mailto:info@mistralys.com',
    'https://github.com'
);
```

## Automatically parse URLs

Use the method `getInfos()` to retrieve [URLInfo](https://github.com/Mistralys/application-utils/wiki/URLInfo) 
instances instead of strings. This allows direct access to information on the URLs.
