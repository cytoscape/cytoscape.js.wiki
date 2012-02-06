# Collection extensions specification

## Introduction

Collection extensions are a mechanism of adding third-party functions to [collections](Collection).

**You must register collection extensions before creating instances of Cytoscape Web.  Otherwise, the function will not be there.**

## Instructions

You can add a function to collections via the extension registration API:

```js
$.cytoscapeweb("collection", "someFunctionName", function( cy ){
  // this function defines eles.someFunctionName
});
```

It's important to note that the reference to the core object, `cy`, is passed automatically as the first parameter to the function definition.  However, when calling the function in your application code, like `cy.someFunctionName()`, you don't include the `cy` argument, as shown in the following example.

Remember:  The `cy` reference is there only in your code definition so you have access to it.  You don't need to worry about passing the reference or using argument placeholders in your application code.

## Example

Here is an example that adds a function named `percent` that returns a value between 0 and 1 inclusive that indicates the percent of the whole graph the elements in the collection make up &mdash; after filtering by the specified selector.

```js
$.cytoscapeweb("collection", "percent", function( cy, selector ){
  var collection = this;
  var filtered = this.filter( selector );

  return filtered.size() / cy.elements().size();
});
```

You can use the function in your application code as follows:

```js
// somewhere in the app...

console.log( "%s percent of the graph is selected nodes", 100 * cy.nodes().percent(":selected") );
```

Note that you don't have to pass a reference of `cy` to the `percent` function.