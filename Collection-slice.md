# eles.slice()

Get a subset of the collection between two indices.

> ## eles.slice( start )
> **start** : The index of the first element to include in the returned collection; all elements after and including this one are included
>
> ## eles.slice( start, end )
> **start** : The index of the first element to include in the returned collection
> **end** : The index of the end of the slice; the element at this index is not included

## Details

This function is useful for getting a "subarray" of the collection.

## Examples

```js
var allButFirstNode = cy.nodes().slice(1);
var secondAndThirdNode = cy.nodes().slice(1, 3); 
```