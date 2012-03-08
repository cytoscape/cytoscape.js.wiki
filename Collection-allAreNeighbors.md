# eles.allAreNeighbors()

Determine whether everything in the specified collection is in the neighbourhood of the element.

> ## eles.allAreNeighbors( elements )
> Gets whether all elements in `elements` are neighbours of the collection
>
> **elements** : The collection that may or may not be in the neighbourhood of the element

## Details

This function returns true if and only if all elements specified in `elements` are in the neighbourhood of `eles`.

## Examples

```js
// graph: n1-n2-n3
var n1 = cy.elements("#n1");
var n2 = cy.elements("#n2");
var n3 = cy.elements("#n3");

n1.allAreNeighbors(n2); // true
n1.allAreNeighbors(n3); // false
n2.allAreNeighbors( n1.collection().add(n3) ); // true
```