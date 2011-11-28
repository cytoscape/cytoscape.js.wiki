# ele.collection()

Make a collection from the element.

> ## ele.collection()

## Details

This function makes a collection from an element or collection, and so it is useful for insuring that you are working with a collection.  This is useful, because collections have some additional functions that elements do not have.

## Examples

```js
var col = foo.collection(); // we don't know if foo is an element or collection

// ...

// we couldn't use col.size() if we didn't insure that col was indeed a collection 
if( col.size() > 3 ){
  // do something
} else {
  // do something else
}
```