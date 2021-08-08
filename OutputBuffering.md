# Avoiding type checks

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

# Usage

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

# Separate buffering scope

The helper uses the native PHP methods, but its checks of the
buffering level and whether the buffering is active are done
separately. 

In practice, this means that calling `isActive()` will return
false if output buffering has been started by the native methods.
Only calls made with the helper are tracked.

> This allows working with the helper even if a script outside
> of your application is already doing output buffering in the
> request.

# Error checks

The helper will do some basic error checking, like trying to stop
the buffer if it has not been started. However, it cannot check
if a buffer has not been closed.

For this, your application must implement its own checks, because
only it knows when a request is completed. It can use the method
`isActive()` to check if buffering is still active, and act 
accordingly.

