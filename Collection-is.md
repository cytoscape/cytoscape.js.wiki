# eles.is()

Determine whether any element in this collection matches a selector.

> ## eles.is( selector )
> Gets whether at least one element in the collection matches the specified selector  
> **selector** : A [selector](Selector) string to compare the collection to
> 
> ## eles.is( function(i, element) )
> Gets whether at least one element in the collection matches the specified filter function  
> **function(i, element)** : A filter function which returns true for elements desired to be in the resultant collection  

## Details

This function is useful on collections of size 1 to determine whether the particular element matches the selector.  It's also useful to tell if any element in the collection matches the selector.

## Examples

```js
var areAnyNodesSelected = cy.nodes().is(":selected");
```