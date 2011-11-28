# ele.openNeighborhood() aka ele.neighborhood()

Get the open neighbourhood of the element.

> ## ele.openNeighborhood()
>
> ## ele.neighborhood()

## Details

`ele.neighborhood()` is an alias of this function, since a neighbourhood is implicitly open unless explicitly requesting a closed neighbourhood via [`ele.closedNeighborhood()`](Element-closedNeighborhood).

This function returns a [collection](Collection) containing the open neighbourhood of `ele`.  The returned collection includes both the edges and the nodes in the neighbourhood.

It is important to note that the returned neighbourhood is open, meaning that `ele` is regularly not included.  However, if `ele` is a collection, then elements in `ele` in the neighbourhood of other elements in `ele` are included.

## Examples

```js
// assume graph n1 =e1=> n2 =e2=> n3
cy.node("n2").openNeighborhood(); // (n1, n3, e1, e2)
cy.node("n1").openNeighborhood(); // (n2, e1)
cy.edge("e1").openNeighborhood(); // (n1, n2)
```