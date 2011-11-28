# ele.closedNeighborhood()

Get the closed neighbourhood of the element.

> ## ele.closedNeighborhood()

## Details

This function returns a [collection](Collection) containing the closed neighbourhood of `ele`.  The returned collection includes both the edges and the nodes in the neighbourhood.

It is important to note that the returned neighbourhood is closed, meaning that all elements of `ele` are included in the neighbourhood.

## Examples

```js
// assume graph n1 =e1=> n2 =e2=> n3
cy.node("n2").closedNeighborhood(); // (n1, n2, n3, e1, e2)
cy.node("n1").closedNeighborhood(); // (n1, n2, e1)
cy.edge("e1").closedNeighborhood(); // (n1, n2, e1)
```