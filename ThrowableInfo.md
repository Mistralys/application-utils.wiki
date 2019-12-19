This class is handy for debugging and keeping track of exceptions: it offers an easy, object oriented interface to access information on an exception. It features an improved trace, and the possibility to serialize the information for storage.

# Basic usage

## Use statements

To be able to work with the throwable info, you will need the following use statements:

```php
use function AppUtils\parseThrowable;
use function AppUtils\restoreThrowable; // optional, see serialization.
```

## Displaying an exception trace

```php
try
{
    throw new Exception(
        'Error message',
        12345
    );
}
catch(Exception $e)
{
    // create an information instance from the exception
    $info = parseThrowable($e);

    // display the string trace
    echo $info;
}
```

## The stack trace

To make it easier to work with the often confusing structure of the standard trace, the throwable info's stack trace is entirely object oriented, and IDE friendly.

This for example, retrieves a list of all classes called in the stack trace.

```php
$info = parseThrowable($exception);

// retrieve all function calls
$calls = $info->getCalls();

$classNames = array();

foreach($calls as $call)
{
    if($call->hasClass()) 
    {
        $classNames[] = $call->getClass();
    }
}
```

## Serialization

The throwable info instance can be serialized to an array, which can easily be stored - for example in a database, file, session, etc. It can then later be restored to a throwable info instance that has the same capabilities as the original.

Example for saving the error data to a file:

```php
// create the data package
$data = parseThrowable($exception)->serialize();

// save the data to a file
FileHelper::saveAsJSON($data, 'error.json');
```

And restoring it later to review the data:

```php
// load the data array from the file
$data = FileHelper::parseJSONFile('error.json');

// create the info instance from the data
$info = restoreThrowable($data);
```