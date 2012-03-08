# edges.codirectedEdges()

Get parallel edges with the same direction as the edges in the collection.

> ## edges.codirectedEdges()
> Gets the codirected edges
> 
> ## edges.codirectedEdges( selector )
> Gets the codirected edges matching the specified selector
>
> **selector** : A selector to filter the codirected edges

## Details

This function returns the parallel edges for an edge, `edge`, who share the same direction as `edge`.  That is, the returned edges have the same source and target as `edge`.  The set of codirected edges includes the calling edge itself (i.e. `edge`).

When called on a collection, this function returns all codirected edges to the edges in the collection, including the edges in the collection.

## Examples

```js
//                  =e1=>
// assume graph  n1 =e2=> n2
//                  <=e3=

cy.edges("#e1").codirectedEdges(); // (e1, e2)
```