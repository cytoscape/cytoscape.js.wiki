# eles.addClass()

Add a class to the elements.

> ## eles.addClass( className )
> * **className** : A space-separated list of classes to add to the element

## Details

This function does not remove previously added classes; it simply adds to the list of classes.

If an element, `ele`, already has a class, say `foo`, and `ele.addClass("foo")` is called, then `ele` is unchanged.

## Examples

```js
var n1 = cy.elements("#n1");
n1.addClass("foo"); // classes: foo
n1.addClass("bar baz"); // classes: foo, bar, baz
```