# cy.edge()
Get an edge by ID.

> ## cy.edge( id )
> * **id** : The ID of the edge to get.

## Details

The function will return `null` if no edge with the specified ID exists in the graph.  Removed elements can not be accessed by `cy.edge()`.

## Examples

Get the edge with ID `e0`:

```js
var e0 = cy.edge("e0");
```