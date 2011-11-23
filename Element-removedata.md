# eles.removeData()

Removes data fields for an element or collection.

> ## eles.removeData()
> 
> ## eles.removeData( key )
> * **key** : The name of the data field to remove
> 
> ## eles.removeData( list )
> * **list** : A string of space-separated data field names to remove, or an array or data field names to remove

## Details

If `eles.removeData()` is called without arguments, it will remove all data for the element or collection.

## Examples

```js
var n1 = cy.node("n1");
n1.data("weight", 56);
console.log( n1.data("weight") ); // 56

n1.removeData("weight");
console.log( n1.data("weight") ); // undefined
```