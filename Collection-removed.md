# ele.removed()

Get whether the element has been removed.

> ## ele.removed()
> Gets whether the element is removed from the graph

## Details

This function returns whether the element has been removed.  If there is more than one element in your collection, you will be returned whether the first element in the collection has been removed.

## Examples

Get whether `n1` has been removed.  Assume some prior reference to the node `n1`.

```js
var removed = n1.removed();
```