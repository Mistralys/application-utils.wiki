# OutputBuffering helper

## Avoiding type checks

This helper makes working with output buffering easier: Usually 
the return values of all output buffering methods can return a 
boolean `false`, which needs to be checked each time. 

As a result, the following is not safe, as `ob_get_clean()` can 
return false (even if it's not likely, it's still bad practice):

```php
function renderContent() : string
{
    ob_start();
    echo 'content';
    return ob_get_clean(); // can return false
}
```

The helper solves this by doing these checks for you, and handling them with exceptions.

## Usage

The `OutputBuffering` class is static, and can be simply used like this:

```php
use \AppUtils\OutputBuffering;

function renderContent() : string
{
    OutputBuffering::start();

    echo 'Content';

    return OutputBuffering::get();
}
```

Compared to the PHP functions, all methods of the helper assume 
you wish to stop the buffering. As a result, the methods `get()` 
and `flush()` automatically stop the buffering.

> If you wish to use the more advanced features of the output 
> buffering, you will have to use the native functions.

