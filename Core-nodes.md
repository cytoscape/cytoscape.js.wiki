# cy.nodes()
Get particular nodes with a [selector](Selector).

> ## cy.nodes( selector )
> * **selector** : The selector.

## Details

If no nodes in the graph match the selector, an empty [collection](Collection) is returned.

## Examples

Get nodes with weight greater than 50:
```js
var collection = cy.nodes("[weight>50]");
```