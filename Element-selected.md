# ele.selected()

Get whether the element is selected.

> ## ele.selected()

## Details

This function returns true if the element is selected.  Otherwise, it returns false.

Where `ele` is a collection, `ele.selected()` returns a boolean for each element in an index-aligned array.

## Examples

```js
var isN1Selected = cy.node("n1").selected();
```