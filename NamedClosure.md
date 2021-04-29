The `NamedClosure` class is used to wrap closures, to be able to describe them and easily identify them again later. It can be used as a direct replacement of the closure.

## Usage

```php
$closure = NamedClosure::fromClosure(
    function() {
        // do something
    },
    'ID or descriptive text of the closure'
);
```

## Getting the information later

Simply check if the callable is a named closure:

```
if($callable instanceof NamedClosure) {
    $origin = $callable->getOrigin();
}
```

## Debugging callables

If all closures are created using the named closure wrapper, they will automatically be recognized by all helpers in the package.

For example, the convert helper's `callback2string()` method:

```php
use AppUtils;

class ExampleObjectCallback
{
    public function doSomething() : void
    {
    }
);

$example = new ExampleObjectCallback();
$closure = NamedClosure::fromObject($example, 'doSomething');

echo ConvertHelper::callback2string($closure);
```

This will output the following string:

```
Closure:ExampleObjectCallback->doSometing();
```
