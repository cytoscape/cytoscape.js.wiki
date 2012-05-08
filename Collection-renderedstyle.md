# ele.renderedStyle()
Get the computed rendered style of the element.

> ## ele.renderedStyle()
> Gets the [style object](StyleObject) in rendered terms
> 
> ## eles.renderedStyle( property )
> Gets the value of a single [visual property](StyleObject) in rendered terms

## Details

This function returns the computed visual style of the element in rendered terms.  That means that the viewport manipulations applied to the core are taken into account, giving you the rendered, on-screen style of the element.

## Examples

Get the rendered height of `n1`:

```js
var h = cy.$("#n1").renderedStyle().height;
```