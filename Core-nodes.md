# cy.nodes(), cy.edges(), cy.elements(), & cy.filter()
Get particular elements with a [selector](Selector) or a [filter function](FilterFunction).

> ## cy.nodes( selector )
> **selector** : A [collection](Collection) of nodes matching this [selector](Selector) are returned.
>
> ## cy.edges( selector )
> **selector** : A [collection](Collection) of edges matching this [selector](Selector) are returned.
>
> ## cy.elements( selector )
> **selector** : A [collection](Collection) of elements (nodes and edges) matching this [selector](Selector) are returned.
>
> ## cy.filter( selector )
> **selector** : A [collection](Collection) of elements (nodes and edges) matching this [selector](Selector) are returned.
>
> ## cy.filter( function(i, element) )
> **function(i, element)** : The [filter function](FilterFunction).  Elements for which this function returns `true` are returned by `cy.filter()` in a [collection](Collection).

## Details

If no elements in the graph match the selector, an empty [collection](Collection) is returned.

The function `cy.$()` acts as an alias to `cy.filter()`:  It's just convenient to save you typing.  You could even take this further by creating an alias to `cy.filter()` yourself, i.e.

```js
var $$ = cy.filter;

$$("node[ weight > 50 ]:selected").data("foo", "bar");
```

In this example, `$$` acts as an entry point to the elements of Cytoscape Web, much as `$` is an entry point to HTMLDomElements in jQuery.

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
collection = cy.filter("[weight>50]"); // works the same as the above line
```

Get nodes with weight greater than 50 with a filter function:
```js
var collection = cy.filter(function(i, element){
  if( element.isNode() && element.data("weight") > 50 ){
    return true;
  }
  return false;
});
```