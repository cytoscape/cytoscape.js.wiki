# eles.eq()

Get the element at a particular index in the collection.

> ## eles.eq( index )
> Gets the element in the collection at the specified index 
>
> **index** : The index of the element to get

## Details

This function returns the element at the specified index.  It is useful for iteration and so on.  Indices start at zero.

## Examples

Get the second node:

```js
var secondNode = cy.nodes().eq(1);
```