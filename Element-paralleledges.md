# edge.parallelEdges()

Get all edges in the graph also between the nodes of this edge.

> ## edge.parallelEdges()

## Details

For an edge, `edge`, connected to nodes `source` and `target`, this function returns all edges in the graph between `source` and `target` including `edge` itself.

## Examples

```js
//                 =e1=>
// assume graph  n1     n2
//                 <=e2=

cy.edge("e1").parallelEdges(); // (e1, e2)
```