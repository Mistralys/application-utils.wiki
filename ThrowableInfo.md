This class is handy for debugging and keeping track of exceptions: it offers an easy, object oriented interface to access information on an exception. It features an improved trace, and the possibility to serialize the information for storage.

# Basic usage

```php
use function AppUtils\parseThrowable;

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

# Serialization

The throwable info instance can be serialized to an array, which can easily be stored - for example in a database, file, session, etc. It can then later be restored to a throwable info instance that has the same capabilities as the original.

Example for saving the error data to a file:

```php
// create the data package
$data = parseThrowable($exception)->serialize();

// save the data
file_put_contents('error.json', json_encode($data));
```

And restoring it later to review the data:

```php
// load the data array from the file
$data = FileHelper::parseJSONFile('error.json');

// create the info instance from the data
$info = restoreThrowable($data);
```