The `parseVariable()` function creates an instance of the `VariableInfo` class, which allows object oriented access to information on any PHP variable. It also offers ways to convert the variable to a human readable text for debugging purposes.

## Usage

```php
$info = parseVariable(new DateTime());

echo $info->toString();
```

Output:

```html
DateTime
```

