# cy.node()
Get a node by ID.

> ## cy.node( id )
> * **id** : The ID of the node to get.

## Details

The function will return `null` if no node with the specified ID exists in the graph.  Removed elements can not be accessed by `cy.node()`.

## Examples

Get the node with ID `n0`:

```js
var n0 = cy.node("n0");
```