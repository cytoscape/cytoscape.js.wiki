# ele.same()

Determine whether this element is the same as another, specified element.

> ## ele.same( otherElement )
> * **otherElement** : Another element to compare to

## Details

This function returns true if the two elements both reference the same element.  If `ele` specifies a collection, then this function works as [`col.allSame()`](Collection-allSame).

## Examples

```js
var n1 = cy.node("n1");
var n2 = cy.node("n2");

var same12 = n1.same(n2); // false
var same11 = n1.same(n1); // true
```