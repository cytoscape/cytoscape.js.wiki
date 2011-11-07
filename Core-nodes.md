# cy.nodes() & cy.edges() & cy.elements()
Get particular elements with a [selector](Selector).

> ## cy.nodes( selector )
> * **selector** : Nodes matching this selector are returned.
>
> ## cy.edges( selector )
> * **selector** : Edges matching this selector are returned.
>
> ## cy.elements( selector )
> * **selector** : Elements (nodes and edges) matching this selector are returned.

## Details

If no elements in the graph match the selector, an empty [collection](Collection) is returned.

## Examples

Get nodes with weight greater than 50:
```js
var collection = cy.nodes("[weight>50]");
```

Get edges with source node `n0`:
```js
var collection = cy.edges("[source=n0]");
```

Get all nodes and edges with weight greater than 50:
```js
var collection = cy.elements("[weight>50]");
```