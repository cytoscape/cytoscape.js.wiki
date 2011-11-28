# ele.hasClass()

Determine whether an element has a particular class.

> ## ele.hasClass( className )
> * **className** : A class to search for

## Details

This function returns true if and only if the element has the specified class.

## Examples

```js
var n1 = cy.node("n1");

n1.addClass("foo"); // classes: foo
if( n1.hasClass("bar") ){
  console.log("it does have class `bar`");
} else {
  console.log("it doesn't have class `bar`");
}
```