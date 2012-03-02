# eles.hide()

Hide the elements.

> ## eles.hide()
> Hides the elements in the collection

## Details

This function modifies the element's bypass such that the element is hidden.

It is important to note that the default SVG renderer modifies the `visibility` visual property to `hidden` when calling this function.

## Examples

```js
cy.node().hide(); // hide all nodes
```