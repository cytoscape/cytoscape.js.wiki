# eles.allAre()

Determine whether all elements in the collection match a selector.

> ## eles.allAre( selector )
> Gets whether all elements in the collection match the specified selector 
>
> **selector** : The [selector](Selector) to match the elements to

## Details

This function returns true if and only if every element in the collection matches the specified selector.

## Examples

```js
var allNodesSelected = cy.nodes().allAre(":selected");
```