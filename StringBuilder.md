The string builder is used to easily concatenate strings in an object oriented way. It is optimized for outputting HTML, with common snippets, and ties into the [Application Localization][] package for translating texts.

The basic principle is that every bit of text is automatically prepended with a space (except the first), to avoid having to add them manually. Each method returns the same `StringBuilder` instance, allowing them to be chained.

# Adding custom methods

All methods are documented to return `$this`, so extending the class is IDE friendly.

For type checks, use the interface `StringBuilder_Interface`, which will match both the original class and all extending classes.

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

## Adding a bit of text without space

```php
echo sb()
  ->add('Foo')
  ->nospace('bar');
```

Output:

```html
Foobar
```

## Adding a bit of HTML code

```php
echo sb()
  ->html('<strong>')
  ->nospace('Text')
  ->html('</strong>');
```

Output:

```html
<strong>Text</strong>
```

> Note the `nospace('Text')`, to avoid adding a space
  before the text.

## Adding text via `sprintf` 

```php
echo sb()->sf('Text with a %1$s.', 'placeholder');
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
<a href="https://github.com/Mistralys/application-utils">AppUtils</a>
```

Opening the link in a new tab/window:

```php
echo sb()->link('AppUtils', 'https://github.com/Mistralys/application-utils', true);
```

Output:

```html
<a href="https://github.com/Mistralys/application-utils" target="_blank">AppUtils</a>
```

### Linking text in a sentence

When linking, you may sometimes want to leave the link text in to make the translator's job easier. 
In this case, the link can be split into the opening and closing tags:

```php
echo t(
    'Check out our %1$sdocumentation%2$s',
    sb()->linkOpen('https://mistralys.com'),
    sb()->linkClose()
);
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
&quot;Quoted text&quot;
```

## Add inline code

```php
echo sb()->code('Monospaced text');
```

Output:

```html
<code>Monospaced text</code>
```

## Add a preformatted text block

```php
echo sb()->pre('Preformatted text');
```

Output:

```html
<pre>Preformatted text</pre>
```

## Add a `<span>` tag with CSS classes

```php
echo sb()->spanned('Some text', 'muted');
```

Output:

```html
<span class="muted">Some text</span>
```

## Add the current time

```php
echo sb()->time();
```

Output:

```html
14:32:11
```

## Add a canned translatable text

These are canned texts that are often used in applications, and which support translation.

### Note

```php
echo sb()->note();
```

Output:

```html
Note:
```

Also available in bold text:

```php
echo sb()->noteBold();
```

Output:

```html
<strong>Note:</strong>
```

### Hint

```php
echo sb()->hint();
```

Output:

```html
Hint:
```

Also available in bold text:

```php
echo sb()->hintBold();
```

Output:

```html
<strong>Hint:</strong>
```


[Application Localization]: https://github.com/Mistralys/application-localization