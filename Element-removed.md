# eles.removed()

Get whether an element or collection has been removed from the graph.

> ## eles.removed()

## Details

Get whether the element(s) have been removed.  In the case of a single element, a single boolean value is returned.  In the case of a collection, an array of booleans is returned with the indices of the array corresponding to the indices of the elements in the collection.

A collection also has other, similar functions, including

 * [`col.noneRemoved()`](Collection-noneRemoved),
 * [`col.anyRemoved()`](Collection-anyRemoved), and
 * [`col.allRemoved()`](Collection-allRemoved).

## Examples

For an element:

```js
var n1 = cy.node("n1");
console.log( n1.removed() ); // false
n1.remove();
console.log( n1.removed() ); // true
```

For a collection:

```js
var col = cy.nodes();
col.filter("[weight > 50]").remove();
var removed = col.removed();
console.log( removed ); // e.g. [ true, false, false, true, false, ... ]

col.each(function(i, ele){
  console.log( removed[i] == ele.removed() ); // indices correspond
});
```