# edges.connectedNodes()

Get the nodes connected to the edges in the collection.

> ## edges.connectedNodes()
> Gets the nodes connected to the edges in the collection
> 
> ## edges.connectedNodes( selector )
> Gets the nodes connected to the edges in the collection; the nodes in the resultant collection are filtered by the specified selector  
>
> **selector** : The selector used to filter the connected nodes

## Details

This function returns the two nodes connected to an edge in a collection.  If `edge` specifies a collection, a collection of all nodes connected to the edges in `edge` is returned.

## Examples

```js
// assume graph n1 =e1=> n2 =e2=> n3

cy.edges("#e1").connectedNodes(); // (n1, n2)

cy.edges("#e1").collection().add( cy.edge("e2") ).connectedNodes(); // (n1, n2, n3)
```