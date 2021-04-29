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
Output:

```html
First sentence. Second sentence. And a last one.
```

## Adding text via `sprintf` 

```php
echo sb()
  ->sf('Text with a %1$s.', 'placeholder');
```

Output:

```html
Text with a placeholder.
```

## Adding bold text

```php
echo sb()->bold('This is bold text.');
```

## Add a linebreak character

```php
echo sb()
  ->add('First sentence.')
  ->eol()
  ->add('Second sentence.');
```

Output:

```html
First sentence.
Second sentence.
```

## Add a `<br>` tag

```php
echo sb()
  ->add('First sentence.')
  ->nl()
  ->add('Second sentence.');
```

Output:

```html
First sentence.<br> Second sentence.
```

## Add a paragraph

Default is to add two `<br>` tags:

```php
echo sb()
  ->add('First sentence.')
  ->para()
  ->add('Second sentence.');
```

Output:

```html
First sentence.<br><br> Second sentence.
```

To add a `<p>` tag instead, specify some content:

```php
echo sb()->para('Some text here');
```
Output:

```html
<p>Some text here</p>
```

## Adding a link tag

```php
echo sb()->link('AppUtils', 'https://github.com/Mistralys/application-utils');
```

Output:

```html
<a href="https://github.com/Mistralys/application-utils" target="_blank">AppUtils</a>
```

Opening the link in a new tab/window:

```php
echo sb()->link('AppUtils', 'https://github.com/Mistralys/application-utils', true);
```

Output:

```html
<a href="https://github.com/Mistralys/application-utils" target="_blank">AppUtils</a>
```

## Adding translated text

```php
echo sb()->t('This text will be translated.');
```

Output (if german translation is available):

```html
Dieser Text wird übersetzt werden.
```

## Add an unordered list

```php
echo sb()->ul(array(
    'Item One',
    'Item Two'
));
```

Output:

```html
<ul>
  <li>Item One</li>
  <li>Item Two</li>
</ul>
```

## Add an ordered list

```php
echo sb()->ol(array(
    'Item One',
    'Item Two',
    'Item Three'
));
```

Output:

```html
<ol>
  <li>Item One</li>
  <li>Item Two</li>
</ol>
```

## Add double-quoted text

```php
echo sb()->quote('Quoted text');
```

Output:

```html
"Quoted text"
```

[Application Localization]: https://github.com/Mistralys/application-localization