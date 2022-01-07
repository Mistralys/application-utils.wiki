The `HTMLTag` helper class can be used to generate individual HTML tags with an easy to use, chainable object-oriented API. 

## Quickstart

```php
use AppUtils;

echo HTMLTag::create('code')
   ->addClass('preformatted')
   ->id('code-snippet')
   ->content('Content here');
```

Output (formatted for readability):

```html
<code class="preformatted" id="code-snippet">
    Content here
</code>
```