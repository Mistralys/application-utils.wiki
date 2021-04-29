The classable trait and matching interface can be used to add HTML element class related methods like `addClass()`, `addClasses()` and the like.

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

- `getArrayOption()`
- `getBoolOption()`
- `getIntOption()`
- `getStringOption()`
