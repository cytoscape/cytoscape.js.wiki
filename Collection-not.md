# eles.not()

Get a new collection without some specified elements.

> ## eles.not( collection )
> **collection** : The elements not to be in the new collection
> 
> ## eles.not( selector )
> **selector** : Elements matching this selector will not be in the new collection

## Details

This function returns a new collection from the current collection without the specified elements.

## Examples

```js
var unselectedNodes = cy.nodes().not(":selected");
```