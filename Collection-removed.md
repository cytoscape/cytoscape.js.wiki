# eles.removed()

Get whether any elements in the collection have been removed.

> ## eles.removed()

## Details

Get whether the element or whether the elements in the collection have been removed.  In the case of a single element, a single boolean value is returned.

In the case of a collection, an index aligned array of booleans is returned such that `col.removed()[i] == col[i].removed()`.

## Examples

Get whether `n1` has been removed.  Assume some prior reference to the node `n1`.

```js
var removed = n1.removed();
```