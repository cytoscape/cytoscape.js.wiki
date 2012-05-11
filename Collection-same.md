# eles.same()

Determine whether this element is the same as another, specified element.

> ## eles.same( otherEles )
> Gets whether the collections are the same  
> **otherEles** : The other elements to compare to
> 
> ## eles.same( selector )
> Gets whether this collection is the same as the collection made by querying the graph with the specified selector  
> **selector** : The selector to make the second collection from

## Details

This function returns true if the two elements both reference the same element.  Both `ele` and `otherElement` should be one element.

You can use `eles.allSame()` as an alias of `eles.same()` if you so prefer.  It may make your code easier to read in some cases.

## Examples

```js
var n1 = cy.nodes("#n1");
var n2 = cy.nodes("#n2");

var same12 = n1.same(n2); // false
var same11 = n1.same(n1); // true
```