A collection is an object that contains a set of [elements](Element).  For the plain object used to create an element when loading a graph, see [the plain element documentation](ElementObject).

## Collection API documentation

You can access the collection API by getting a collection from the graph.  You can get elements via the [graph manipulation and accessor functions](Graph) in the core object API.

 * [Graph manipulation](CollectionGraphManipulation) : adding and removing elements from the graph
 * [Data & group](CollectionData) : storing and reading client data for elements, and reading an elements' groups
 * [Dimensions & positioning](CollectionPositioning) : reading and manipulating dimensions and position
 * [Styling](CollectionStyle) : reading and altering visual style
 * [Selection](CollectionSelection) : setting and getting whether elements are selected
 * [Events](CollectionEvents) : handling events
 * [Graph theory](CollectionGraphTheory) : useful graph theory functions for accessing statistics of, traversing about, and modifying collections

## Details

A collection has an extended version of the [element API](Element):  Every function that an element has can also be used on a collection&mdash;it's like calling the function on each individual element.  However, functions that would return a value for an element return in-order arrays of values for collections.  For example:

```js
var col = cy.nodes();
var data = col.data();
var shouldBeTrue = data[1] == col.eq(1).data();
var alsoTrue = data[2] == col[2].data();
```

Elements in the collection can be accessed similar to in an array, using an index and the `length` property of the collection:

```js
var col = cy.elements();
for(var i = 0; i < col.length; i++){
  col[i].data("foo", "bar");
}

// this loop is the same as above
for(var i = 0; i < col.size(); i++){ 
  col.eq(i).data("foo", "bar");
}

// this loop is also the same as above
$.each(col, function(i, ele){
  ele.data("foo", "bar");
});

// and so is this loop 
col.each(function(i, ele){
  ele.data("foo", "bar");
});
```

When a function would return an array of elements, a collection is returned.  Of course, the collection can be treated as an array, if so desired.