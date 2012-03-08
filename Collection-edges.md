# eles.edges()

Get the edges in the collection matching an optional selector.

> ## eles.edges()
> Get the edges in the collection
> 
> ## eles.edges( selector )
> Gets the edges in the collection matching the specified selector  
>
> **selector** : Edges matching this [selector](Selector) will be returned

## Details

This function acts a shorthand for `eles.filter("edge")`.

## Examples

```js
var elements = cy.elements();
var unselectedEdges = elements.edges(":unselected");
```