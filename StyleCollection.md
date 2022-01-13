Utility class used to store a list of CSS styles, with an easy-to-use chainable interface. Supports both inline styles and generating styles for style sheets.

## Quick start

```
use AppUtils;

StyleCollection::create()
    ->style('display', 'block')
    ->style('width', '100%')
    ->display();
```

Will output:

```css
display:block;width:100%
```