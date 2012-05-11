# eles.anySame()

Determine whether this collection contains any of the same elements as another collection.

> ## eles.anySame( collection )
> Gets whether any element in the collection is the same as any element in `collection`  
> **collection** : The set of elements to compare to
> 
> ## eles.anySame( selector )
> Gets whether any element in the collection is the same as any element in the collection built from querying the graph with the specified selector (essentially, gets whether any element in the collection matches the selector)  
> **selector** : The selector to make the second collection from 

## Details

This function returns whether the two collections have any overlap.  That is, this function returns true if and only if the intersection of the two collections is non-empty.

## Examples

```js
var more = cy.nodes("[weight >= 25]");
var less = cy.nodes("[weight <= 75]");

console.log( "Are there any nodes both in `more` and `less`? %s", more.anySame(less) );
```