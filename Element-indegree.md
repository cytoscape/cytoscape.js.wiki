# node.indegree()

Get the indegree of the node, the number of incoming edge connections it has.

> ## node.indegree()

## Details

This function returns the number of incoming edge connections a node has, that is, the number of times the node is specified as target for an edge in the graph.

## Examples

```js
// assume graph n1 => n2 => n3

cy.node("n2").indegree(); // 1
```