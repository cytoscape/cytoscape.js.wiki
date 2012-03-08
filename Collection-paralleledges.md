# edges.parallelEdges()

Get all edges in the graph also between the nodes of any of the edges in the collection.

> ## edges.parallelEdges()
> Gets the parallel edges
>
> ## edges.parallelEdges( selector )
> Gets the parallel edges matching the specified selector  
>
> **selector** : A [selector](Selector) to filter the parallel edges

## Details

For an edge, `edge`, connected to nodes `source` and `target`, this function returns all edges in the graph between `source` and `target` including `edge` itself.

For a collection of edges, this function returns all parallel edges in the graph including the edges in the collection.

## Examples

```js
//                 =e1=>
// assume graph  n1     n2
//                 <=e2=

cy.edges("#e1").parallelEdges(); // (e1, e2)
```