# cy.node() & cy.edge()
Get an element by ID.

> ## cy.node( id )
> * **id** : The ID of the node to get.
>
> ## cy.edge( id )
> * **id** : The ID of the edge to get.

## Details

The function will return `null` if no element with the specified ID exists in the graph.  Removed elements can not be accessed by `cy.node()` or `cy.edge()`.

## Examples

Get the node with ID `n0` and edge with ID `e0`:

```js
var n0 = cy.node("n0");
var e0 = cy.edge("e0");
```