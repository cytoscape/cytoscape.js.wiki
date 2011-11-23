# eles.isNode()

Get whether an element is a node, or get whether each element in a collection is a node.

> ## eles.isNode()

## Details

For a collection, an index-aligned array of boolean values is returned such that `col.isNode()[i] == col[i].isNode()`.  There are several similar functions for collections:

 * [`col.noneAreNodes()`](Collection-noneAreNodes)
 * [`col.anyIsNode()`](Collection-anyIsNode)
 * [`col.allAreNodes()`](Collection-allAreNodes)

## Examples

```js
var isItANode = cy.node("n1").isNode(); // true
```