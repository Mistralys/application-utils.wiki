## Avoiding type checks

This helper makes working with output buffering easier: The 
return values of all output buffering methods can return a 
boolean `false`, which must be checked each time. 

As a result, the following is not safe:

```php
function renderContent() : string
{
    ob_start();
    echo 'content';
    return ob_get_clean(); // can return false
}
```

> Even if it is unlikely to fail, it is still bad practice.

The helper solves this by doing these checks for you, and 
handling them with exceptions.

## Usage

The `OutputBuffering` class is static, and can be simply 
used like this:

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

### Examples

#### Getting the buffer

Fetching the content of the buffer into a variable.

```php
use \AppUtils\OutputBuffering;

OutputBuffering::start();

echo 'Content';

$content = OutputBuffering::get();
```

#### Flushing the buffer

Flush the content of the buffer to standard output.

```php
use \AppUtils\OutputBuffering;

OutputBuffering::start();

echo 'Content';

OutputBuffering::flush();
```

#### Clearing the buffer

Stop the buffer, without using its contents.

```php
use \AppUtils\OutputBuffering;

OutputBuffering::start();

echo 'Content';

OutputBuffering::stop();
```


## Separate buffering scope

The helper uses the native PHP methods, but all checks of the
buffering level and whether the buffering is active are done
separately from the native PHP methods. 

In practice, this means that calling `isActive()` will return
`false` if output buffering has not been started by the helper.
Only calls made with the helper are tracked.

> This means that you can safely mix native calls with the 
> helper's methods.

## Error checks

The helper will do some basic error checking, like trying to stop
the buffer if it has not been started. However, it cannot check
if a buffer has not been closed.

For this, your application must implement its own checks, because
only it knows when a request is completed. It can use the method
`isActive()` to check if buffering is still active, and act 
accordingly.

### Shutdown function check

One way to verify if all buffers have been stopped correctly is
to do this during shutdown, and store a log message (since 
exceptions cannot be thrown at shutdown). This can then be evaluated
later to identify where in the application the buffers are not
stopped correctly.

```php
register_shutdown_function('checkBuffers');

function checkBuffers() : void
{
    if(OutputBuffering::isActive()) 
    {
        // Not all buffers are stopped.
        // Log this somewhere
    }
}
```

> This can also be used to check the native PHP buffering.