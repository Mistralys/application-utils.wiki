The string builder is used to easily concatenate strings in an object oriented way. It is optimized for outputting HTML, with common snippets, and ties into the [Application Localization][] package for translating texts.

The basic principle is that every bit of text that is added is automatically prepended with a space.

# Examples

## Translated text with a link

```php
use AppUtils;

sb()->t(
  'Discover our %1$s!', 
  sb()->link(t('company website'), 'https://mistralys.eu')
);
```

[Application Localization]: https://github.com/Mistralys/application-localization