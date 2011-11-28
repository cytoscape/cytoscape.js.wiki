# node.degree()

Get the degree of the node, the number of edge connections it has.

> ## node.degree()

## Details

This function returns the number of edge connections a node has, that is, the number of times the node is specified as source and target for an edge in the graph.  A loop counts as two connections to its node.

## Examples

```js
// assume graph n1 => n2 => n3

cy.node("n2").degree(); // 2
```