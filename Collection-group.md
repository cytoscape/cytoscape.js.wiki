# ele.group()

Get the group string for the element.

> ## ele.group()
> Get the group string for the element.

## Details

For a node, `nodes` is returned.  For an edge, `edges` is returned.

## Examples

```js
// get group of node `n1`
var group = cy.nodes("#n1").group(); // "nodes"
```