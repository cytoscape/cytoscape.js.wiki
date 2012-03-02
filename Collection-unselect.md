# eles.unselect()

Make the elements no longer selected.

> ## eles.unselect()
> Unselects all elements in the collection

## Details

This function makes all elements in the collection not selected.

## Examples

Unselect nodes with weight greater than 50:

```js
cy.nodes("[weight > 50]").unselect();
```