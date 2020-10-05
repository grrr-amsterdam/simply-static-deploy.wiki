# Troubleshooting


## Missing HTML attributes


If you're missing HTML attributes, make sure you're rendering a space between them. This error has been known to cause attributes to disappear.

Example:

```html
<div data-foo="1"data-bar="2">
  ...
</div>
```

Fix by applying whitespace between the attributes:

```html
<div data-foo="1" data-bar="2">
  ...
</div>
```