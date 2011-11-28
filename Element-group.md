# ele.group()

Get the group string for an element or collection.

> ## ele.group()

## Details

For a node, `nodes` is returned.  For an edge, `edges` is returned.

For a collection, an aligned-index array of group strings is returned such that `col.group()[i] == col[i].group()`.

## Examples

```js
// get group of node `n1`
var group = cy.elements("[id = n1]")[0].group(); // group == "nodes"
```