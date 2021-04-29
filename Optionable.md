The optionable trait and matching interface are a handy tie-in to make any class support options. It provides methods like `setOption()`, `getOption()` and the like.

Trait: `Traits_Optionable`  
Interface: `Interface_Optionable`

## Usage

```php

use AppUtils;

class ExampleClass implements Interface_Optionable
{
   use Traits_Optionable;

   public function getDefaultOptions() : array
   {
       return array(
           'optionName' => 'default_value'
       );
   }
}
```

## Methods

**Setting options**

- `setOption()`
- `setOptions()`

**Getting options**

- `getOption()`
- `getOptions()`
- `hasOption()`

**Type flavored getters**

These methods guarantee the variable type that is returned.

- `getArrayOption()`
- `getBoolOption()`
- `getIntOption()`
- `getStringOption()`
