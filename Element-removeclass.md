# ele.removeClass()

Remove a class from the element.

> ## ele.removeClass( className )
> * **className** : A space-separated list of classes to remove from the element

## Details

If the element does not have a class, then calling `ele.removeClass()` has no effect.

## Examples

```js
var n1 = cy.node("n1");

n1.addClass("foo"); // classes: foo
n1.removeClass("bar"); // classes: foo (i.e. this line has no effect)
n1.removeClass("foo"); // no classes left
```