The string builder is used to easily concatenate strings in an object oriented way. It is optimized for outputting HTML, with common snippets, and ties into the [Application Localization][] package for translating texts.

The basic principle is that every bit of text is automatically prepended with a space (except the first), to avoid having to add them manually. Each method returns the same `StringBuilder` instance, allowing them to be chained.

# Examples

## Adding bits of text

```php
echo sb()
  ->add('First sentence.')
  ->add('Second sentence.')
  ->add('And a last one.');
```

## Adding text via `sprintf` 

```php
echo sb()
  ->sf('Text with a %1$s.', 'placeholder');
```

## Adding bold text

```php
echo sb()->bold('This is bold text.');
```

## Add a linebreak character

```php
echo sb()->eol();
```

## Add a `<br>` tag

```php
echo sb()->nl();
```

## Add a paragraph

Default is to add two `<br>` tags:

```php
echo sb()->para();
```

To add a `<p>` tag instead, specify some content:

```php
echo sb()->para('Some text here');
```

## Adding a link tag

```php
echo sb()->link('AppUtils', 'https://github.com/Mistralys/application-utils');
```

Opening the link in a new tab/window:

```php
echo sb()->link('AppUtils', 'https://github.com/Mistralys/application-utils', true);
```

## Adding translated text

```php
echo sb()->t('This text will be translated.');
```

[Application Localization]: https://github.com/Mistralys/application-localization