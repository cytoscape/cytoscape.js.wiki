# Frequently asked questions

## A function isn't returning values for every element in the collection.  What's wrong?
Nothing is wrong.  Some functions &mdash; prefixed with `ele`, `node`, or `edge`, such as `ele.someFunction()` &mdash; are meant to be run on collections of size one.  This follows the jQuery convention.

```js
// jquery example
var bar = $(".foo").data("bar"); // gives value of bar for 1st element with class foo

// cytoscape web example
var bar = cy.elements(".foo").data("bar"); // gives value of bar for 1st element with class foo
```