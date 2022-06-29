This helper class is designed to be static analysis and refactoring-friendly when working with dynamic class names and composer autoloading.

## Dynamic class names

When building class names dynamically, refactoring becomes difficult, and returning a specific class instance means you have to do a lot of `instanceof` calls, throwing exceptions if the object is not what you expected. The class has two methods for this:

### `requireObjectInstanceOf`

This method can be passed an object instance and the expected class name, and will throw an exception if the object is not an instance of this class. The return value is documented as returning an instance of that class for static analysis tools like [PHPStan][]. 

```php
function getInstance() : ExpectedClassName
{
    $class = 'Example\Dynamically\Built\ClassName';

    return ClassHelper::requireObjectInstanceOf(
        ExpectedClassName::class,
        new $class()
    );
}
```

> It is also designed to write more concise code, which is easy to read.

### 

### Composer class loader

In a Composer project, the method `getClassLoader()` will return an instance of Composer's `ClassLoader` class, for advanced functionality.
 

[PHPStan]: https://phpstan.org/user-guide/getting-started