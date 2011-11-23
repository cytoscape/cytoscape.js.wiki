# The core Cytoscape Web object

## Core API documentation

The core object is your interface to the Cytoscape Web visualisation.  It is your entry point to Cytoscape Web:  All of Cytoscape Web's features are accessed through this object.

The core object has a number of functions, which are detailed in the categories below.

 * [Initialisation](CoreInitialisation): creating an instance of Cytoscape Web
 * [Viewport manipulation](CoreViewport): manipulating the view of the nodes and edges (e.g. panning and zooming)
 * [Graph manipulation](CoreGraph): accessing, loading, adding, and removing [elements](wiki/Element) from the graph
 * [Events](CoreEvents): handling events
 * [Extensions](CoreExtensions): Extensions to the core, including layouts, styling, and exporting

## Other important objects

In addition, there are a few objects that are integral to using Cytoscape Web:

 * [Element](Element): a node or an edge
 * [Collection](Collection): a set of elements
 * [Selector](Selector): a string used to select elements in the graph
 * [Style object](StyleObject) : an object used to describe the visual style of the graph
 * [Layout object](LayoutObject) : an object used to describe a layout to apply to the graph
 * [Export object](ExportObject) : an object used to describe an export format to export the graph to
 * [Position object](PositionObject) : an object used to describe a node's position
 * [Dimensions object](DimensionsObject) : an object used to describe a node's dimensions


## Notation

This is the documentation for the core Cytoscape Web object, referred to throughout this documentation as `cy` (i.e. `var cy = ...`), as "the core object", or simply as "the core".

There are several types that different functions can be executed on, and the variable names used to denote these types in the documentation are outlined below.

For elements and collections:

```plain
                                    Works for
* ele.func() ...................... any element or collection
      * col.func() ................ only for a collection of elements (can have both edges and nodes)
      * node.func() ............... only a node or a collection of nodes
            * nodes.func() ........ only a collection of nodes
      * edge.func() ............... only works for an edge or a collection of edges
            * edges.func() ........ only works for a collection of edges
```

For the core:

 * `cy.func()` : works for the [core](Core)
 * `cy.background().func()` : works for the background
