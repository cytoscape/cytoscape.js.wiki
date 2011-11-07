# cy.fit()

Pans the graph to the centre of a [collection](Collection) and adjusts the zoom level so that all elements in the collection just fit to the bounds of Cytoscape Web's container HTML element.

> ## cy.fit( collection )
> * **collection** : The [collection](Collection) to fit the graph to.
>
> ## cy.fit( element )
> * **element** : The [element](Element) to fit the graph to.

## Details

If an empty collection or no collection is specified, then the graph is fit to all nodes and edges in the graph.

## Examples

Fit the graph to the neighbourhood of node `n0`:
```js
var collection = cy.node("n0").neighborhood();
cy.fit(collection);
```