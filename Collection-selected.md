# ele.selected()

Get whether the element is selected.

> ## ele.selected()
> Gets whether the element is selected

## Details

This function returns true if the element is selected.  Otherwise, it returns false.

For collections, whether the first element is selected is returned.

## Examples

```js
var isN1Selected = cy.nodes("#n1").selected();
```