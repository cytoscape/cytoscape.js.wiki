An element is the object that represents a node or edge in a graph.  For the plain object used to create an element when loading a graph, see [the plain element documentation](ElementObject).

## Element API documentation

You can access the element API by getting an element from the graph.  You can get elements via the [graph manipulation and accessor functions](Graph) in the core object API.

 * [Graph manipulation](ElementGraphManipulation) : adding and removing an element
 * [Data, classes, & group](ElementData) : storing and reading client data for an element, adding and removing classes, and reading an element's group
 * [Dimensions & positioning](ElementPositioning) : reading and manipulating an element's dimensions and position
 * [Styling](ElementStyle) : reading and altering an element's visual style
 * [Selection](ElementSelection) : setting and getting whether an element is selected
 * [Events](ElementEvents) : handling events
 * [Graph theory](ElementGraphTheory) : useful graph theory functions

## Element typing (aka "group")

The type of an element&mdash;whether it is a node or an edge&mdash;is determined by its group.  It is an immutable property, which can be accessed via the [`ele.group()`](Element-group) function.

It is important to note that some element functions only work on nodes and others only work on edges.  These functions are denoted by `node.someFunction()` or `edge.someFunction()` rather than `ele.someFunction()`.