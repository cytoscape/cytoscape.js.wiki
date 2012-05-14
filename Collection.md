A collection is an object that contains a set of [elements](Element).  For the plain object used to create an element when loading a graph, see [the plain element documentation](ElementObject).

## Collection API documentation

You can access the collection API by getting a collection from the graph.  You can get elements via the [graph manipulation and accessor functions](CoreGraph) in the core object API.

 * [Graph manipulation](CollectionGraphManipulation) : adding and removing elements from the graph
 * [Data & group](CollectionData) : storing and reading client data for elements, and reading an elements' groups
 * [Dimensions & positioning](CollectionPositioning) : reading and manipulating dimensions and position
 * [Styling](CollectionStyle) : reading and altering visual style
 * [Animation](CollectionAnimation) : animating visual style and position
 * [Selection](CollectionSelection) : setting and getting whether elements are selected
 * [Events](CollectionEvents) : handling events
 * [Comparison](CollectionComparison) : comparing elements
 * [Tranversing & iteration](CollectionTraversing) : iterating and traversing over collections
 * [Statistics](CollectionStatistics) : statistics about nodes and edges

## Details

A collection contains a set of nodes and edges.  Calling a function applies the function to all elements in the collection.  When reading values from a collection, `eles.data()` for example, the value of the first element in the collection is returned.  This follows the jQuery convention.  For example:

```js
// assume graph:
// n1[weight = 10], n2[weight = 60], n3[weight = 90]

var weight = cy.nodes().data("weight"); // returns 10
```

You can insure that you're reading from the element you want by using a [selector](Selector) to narrow down the collection to one element (i.e. `eles.size() == 1`) or the [`eles.eq()`](Collection-eq) function.