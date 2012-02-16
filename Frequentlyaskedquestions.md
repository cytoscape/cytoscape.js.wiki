# Frequently asked questions

## A function isn't returning values for every element in the collection.  What's wrong?
Nothing is wrong.  Some functions &mdash; prefixed with `ele`, `node`, or `edge`, such as `ele.someFunction()` &mdash; are meant to be run on collections of size one.  This follows the jQuery convention.

```js
// jquery example
var bar = $(".foo").data("bar"); // gives value of bar for 1st element with class foo

// cytoscape web example
var bar = cy.elements(".foo").data("bar"); // gives value of bar for 1st element with class foo
```

## Why doesn't the arbor layout work for me?
The problem is probably how you've set things up rather than the layout's fault.  For the arbor layout to work,

* `arbor.js` must be included in a `<script>` tag in your webapp in addition to `jquery.cytoscapeweb.layout.arbor.js`,  
* `arbor.js` must not be combined with other files (as in concatenating and minifying your production code),  
* `arbor.js` must be the version provided with `jquery.cytoscapeweb.layout.arbor.js` (we patched it with some bugfixes), and  
* `arbor.js` must be on the same domain and protocol (e.g. HTTP/HTTPS) as the webapp (for webworkers to work properly).