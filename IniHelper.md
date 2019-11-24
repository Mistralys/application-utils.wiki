Helper class for reading, modifying and writing INI files, with some features that the native PHP implementation does not offer.

## Features

* When saving, preserve the original ini file formatting (including comments)
* Duplicate key names support (like the extensions list in php.ini)
* Easily change and add values
* Preserve original line ending style
* Support for single and double quote styles for values

## Creating a helper instance

There are three factory methods:

```php
// open an existing ini file
$ini = IniHelper::createFromFile('/path/to/file.ini');
```

```php
$content = "variable=value";

// use an existing INI string
$ini = IniHelper::createFromString($content);
```

```php
// Start with an empty INI helper
$ini = IniHelper::createNew();
```

## Reading values

The simplest way is to fetch an array of all values:

```php
$values = $ini->toArray();
```

Or to fetch the values of a specific section:

```php
if($ini->sectionExists('sectionname')) 
{
    $values = $ini->getSection('sectionname')->toArray();
}
```

## Setting values

### Single values

Setting or overwriting an existing variable:

```php
$ini->setValue('varname', 'newvalue');
```

A variable in a section can be set with the path notation using `/` as separator after the section name:

```php
$ini->setValue('sectionname/varname', 'newvalue');
```

Note that if the section does not exist, it is automatically added.

### Multiple values

When using an array of values as parameter, the variable is automatically converted to duplicate keys:

```php
$ini->setValue('multiple', array('foo', 'bar', 'foobar'));
```
INI output:

```
multiple=foo
multiple=bar
multiple=foobar
```

NOTE: If a variable with multiple values already exists, it is overwritten, and only the specified values are kept. In the same way, setting a multiple values variable to a single value deletes all existing values, effectively converting it to a single value variable.

### Adding values to duplicate keys

The `addValue` method can be used to append values to a variable, while keeping the existing values:

INI content:
```
foo=bar
foo=foobar
``` 

```php
$ini->addValue('foo', 'barfoo');
```

INI output:

```
foo=bar
foo=foobar
foo=barfoo
```

## Saving changes

Changes can be saved either to a file to to a string:

```php
// save to a file, creating it as necessary
$ini->saveToFile('/path/to/file.ini');
```

```php
// get the INI file contents as string
$content = $ini->saveToString();
```

It is also possible to get the INI string for a single section:

```php
if($ini->sectionExists('sectionname')) 
{
    $content = $ini->getSection('sectionname')->toString();
}
```

## INI formatting

### Values quote style

Values can be quoted, but do not have to be. The only time you must use quotes is if you wish to preserve whitespace.

Quote style can be either single quotes or double quotes. Example:

```
foo="   bar   "
bar='   foo   '
```

### Section names

The naming of section names is entirely free, including PHP keywords. There are only two restrictions:

* They cannot contain slashes, as these are used in variable paths.
* Any whitespace around the name is automatically trimmed.
