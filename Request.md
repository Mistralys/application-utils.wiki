# The Request class

This class simplifies access to request parameters, along with a number of validation methods.

## Configuration

No configuration needed: simply create a new instance of the Request class.

```php
$request = new \AppUtils\Request();
```

## Getting parameters

The basic way is to access parameters without any validation:

```php
$param = $request->getParam('foo');
```
By default, if a parameter does not exist, this will return `NULL`. You can specify a default value instead:

```php
// if the parameter does not exist, return `bar`
$param = $request->getParam('foo', 'bar');
```
NOTE: Since the `getParam` method is type independent, it is recommended to always specify a default value.

## Validating parameters

To validate parameters, you have to register them. Once registered, the validation will be applied automatically every time you with to access it.

For example, if you have a parameter that contains an integer:

```php
// register the parameter once
$request->registerParam('myparam')->setInteger();

// When retrieving it, the validation is applied.
$int = $request->getParam('myparam', 0);
```

If you only need to access a parameter once, you can use this shorter syntax:

```php
$int = $request->registerParam('myyparam')->setInteger()->get(0);
```

## Filtering parameters

Filters can be run on the parameters _before they are validated_. This is useful for sanitizing values before accessing them, but also to allow more complex value scenarios.

For example, adding a simple trim filter to remove white space around the parameter:

```php
$param = $request->registerParam('foo')->addFilterTrim()->get('');
```

Filters can be chained: they are applied in the order they are added to the parameter.

```php
// this will trim spaces leftover after stripping tags.
$param = $request->registerParam('foo')
->addStripTagsFilter()
->addFilterTrim()
->get();
```

## Validation types

