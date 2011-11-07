# cy.center()

Pans the graph to the centre of a [collection](Collection).

> ## cy.center( collection )
> * **collection** : The [collection](Collection) to centre the graph on.
>
> ## cy.center( element )
> * **element** : The [element](Element) to centre the graph on.

## Details

If an empty collection or no collection is specified, then the graph is centred on all nodes and edges in the graph.

## Examples

Centre the graph on node `n0`:
```js
var n0 = cy.node("n0");
cy.center(n0);
```