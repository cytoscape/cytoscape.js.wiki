# eles.isEdge()

Get whether an element is an edge, or get whether each element in a collection is an edge.

> ## eles.isEdge()

## Details

For a collection, an index-aligned array of boolean values is returned such that `col.isEdge()[i] == col[i].isEdge()`.  There are several similar functions for collections:

 * [`col.noneAreEdges()`](Collection-noneAreEdges)
 * [`col.anyIsEdge()`](Collection-anyIsEdge)
 * [`col.allAreEdges()`](Collection-allAreEdges)

## Examples

```js
var isItAnEdge = cy.edge("e1").isEdge(); // true
```