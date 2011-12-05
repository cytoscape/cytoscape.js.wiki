# eles.neighborhood() et al

> ## eles.neighborhood()
> ## eles.openNeighborhood()
> Get the open neighbourhood of the elements
>
> ## eles.closedNeighborhood()
> Get the closed neighbourhood of the elements

## Details

**Neighbourhood** : For a set of elements, the neighbourhood is the set of edges connected to the nodes in the collection and the nodes connected to the other ends of those edges.  A neighbourhood is implicitly open.

**Open neighbourhood** : An open neighbourhood is one that does not include the original collection.  However, interconnected subsets of the collection are included in the open neighbourhood.  For example, for graph `n1 => n2 => n3`, the open neighbourhood of collection (n1, n2) includes both n1 and n2, since n1 is in the neighbourhood of n2 and n2 is in the neighbourhood of n1.

**Closed neighbourhood** : A closed neighbourhood includes the original collection.

## Examples

```js
// assume graph n1 =e1=> n2 =e2=> n3
cy.elements("#n2").neighborhood();       // (n1,     n3, e1, e2) 
cy.elements("#n2").closedNeighborhood(); // (n1, n2, n3, e1, e2)
```