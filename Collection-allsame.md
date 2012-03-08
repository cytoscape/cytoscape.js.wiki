# eles.allSame()

Determine whether this collection contains any of the same elements as another collection.

> ## eles.allSame( collection )
> Gets whether the collection contains exactly all the same elements as `collection`
>
> **collection** : The collection to compare to

## Details

This function returns whether two collections have exactly the same set of elements.  That is, this function returns true if and only if the intersection of the collections is equal to both collections.

## Examples

```js
var same = cy.nodes().allSame( cy.edges() ); // false
```