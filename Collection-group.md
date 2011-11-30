# ele.group()

Get the group string for the element.

> ## ele.group()
> Get the group string for the element.

## Details

For a node, `nodes` is returned.  For an edge, `edges` is returned.  If there is more than one element in the collection, the group string for the first element in the collection is returned.

## Examples

```js
// get group of node `n1`
var group = cy.nodes("#n1").group(); // "nodes"
```