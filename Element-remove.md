# eles.remove()

Remove the element or collection from the graph.

> ## eles.remove()

## Details

Removes the elements or collection of elements from the graph.  You can still access these elements through references to them in memory, but some functions will not work.  For example, `ele.neighborhood()` will not work, since `ele` is not in the graph, and so, has no neighborhood.

## Examples

```js
var removed = cy.nodes("[weight > 50]").remove();
// can still access removed nodes via `removed` variable
```