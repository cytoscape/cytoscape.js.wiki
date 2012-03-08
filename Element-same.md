# ele.same()

Determine whether this element is the same as another, specified element.

> ## ele.same( otherElement )
> Gets whether the element is the same element as `otherElement`
>
> **otherElement** : Another element to compare to

## Details

This function returns true if the two elements both reference the same element.  Both `ele` and `otherElement` should be one element. 

## Examples

```js
var n1 = cy.nodes("#n1");
var n2 = cy.nodes("#n2");

var same12 = n1.same(n2); // false
var same11 = n1.same(n1); // true
```