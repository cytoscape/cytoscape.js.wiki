# ele.anySame()

Determine whether this collection contains any of the same elements as another collection.

> ## ele.anySame( collection )
> Gets whether any element in the collection is the same as any element in `collection`
>
> **collection** : The set of elements to compare to

## Details

This function returns whether the two collections have any overlap.  That is, this function returns true if and only if the intersection of the two collections is non-empty.

## Examples

```js
var more = cy.nodes("[weight >= 25]");
var less = cy.nodes("[weight <= 75]");

console.log( "Are there any nodes both in `more` and `less`? %s", more.anySame(less) );
```