# node.outdegree()

Get the outdegree of the node, the number of outgoing edge connections it has.

> ## node.outdegree()

## Details

This function returns the number of outgoing edge connections a node has, that is, the number of times the node is specified as source for an edge in the graph.

## Examples

```js
// assume graph n1 => n2 => n3

cy.node("n2").outdegree(); // 1
```