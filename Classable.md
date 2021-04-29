The classable trait and matching interface can be used to add HTML element class related methods like `addClass()`, `addClasses()` and the like.

Trait: `Traits_Classable`  
Interface: `Interface_Classable`

## Usage

```php

use AppUtils;

class HTMLElement implements Interface_Classable
{
   use Traits_Classable;
}
```

## Methods

- `addClass()`
- `addClasses()`
- `classesToAttribute()` - Returns a string like `class="foo bar"`
- `classesToString()` - Returns a string like `foo bar`
- `getClasses()`
- `hasClass()`
- `removeClass()`
