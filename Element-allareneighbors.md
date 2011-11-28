# ele.allAreNeighbors()

Determine whether everything in the specified collection is in the neighbourhood of the element.

> ## ele.allAreNeighbors( elements )
> * **elements** : The element or collection that may or may not be in the neighbourhood of the element

## Details

This function returns true if and only if all elements specified in `elements` are in the neighbourhood of `ele`.

## Examples

```js
// graph: n1-n2-n3
var n1 = cy.node("n1");
var n2 = cy.node("n2");
var n3 = cy.node("n3");

n1.allAreNeighbors(n2); // true
n1.allAreNeighbors(n3); // false
n2.allAreNeighbors( n1.collection().add(n3) ); // true
```