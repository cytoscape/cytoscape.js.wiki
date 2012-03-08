# eles.not()

Get a new collection without some specified elements.

> ## eles.not( collection )
> Gets a new collection from the current collection without the specified elements  
>
> **collection** : The elements not to be in the new collection
> 
> ## eles.not( selector )
> Gets a new collection from the current collection without those elements matching the specified selector  
>
> **selector** : Elements matching this selector will not be in the new collection

## Details

This function returns a new collection from the current collection without the specified elements.

## Examples

Get unselected nodes:

```js
var unselectedNodes = cy.nodes().not(":selected");
```

Get all nodes but `n1`:

```js
var n1 = cy.nodes("#n1");
var allButN1 = cy.nodes().not( n1 );
```