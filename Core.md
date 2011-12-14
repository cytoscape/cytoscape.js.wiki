# The core Cytoscape Web object

## Core API documentation

The core object is your interface to the Cytoscape Web visualisation.  It is your entry point to Cytoscape Web:  All of Cytoscape Web's features are accessed through this object.

The core object has a number of functions, which are detailed in the categories below.

 * [Initialisation](CoreInitialisation) : Creating an instance of Cytoscape Web
 * [Viewport manipulation](CoreViewport) : Manipulating the view of the nodes and edges (e.g. panning and zooming)
 * [Graph manipulation](CoreGraph) : Accessing, loading, adding, and removing [elements](wiki/Element) from the graph
 * [Events](CoreEvents) : Handling events
 * [Extensions](CoreExtensions) : Extensions to the core, including layouts, styling, and exporting

## Other important objects

In addition, there are a few objects that are integral to using Cytoscape Web:

 * [Collection](Collection) : A set of elements (nodes and edges)
 * [Selector](Selector) : A string used to select elements in the graph
 * [Event types](EventTypes) : A string used to distinguish event types
 * [Style object](StyleObject) : An object used to describe the visual style of the graph
 * [Layout object](LayoutObject) : An object used to describe a layout to apply to the graph
 * [Export object](ExportObject) : An object used to describe an export format to export the graph to
 * [Position object](PositionObject) : An object used to describe a node's position
 * [Dimensions object](DimensionsObject) : An object used to describe a node's dimensions

## Notation

This is the documentation for the core Cytoscape Web object, referred to throughout this documentation as `cy` (i.e. `var cy = ...`), as "the core object", or simply as "the core".

There are several types that different functions can be executed on, and the variable names used to denote these types in the documentation are outlined below.

 * `cy.func()` : works for the core
 * `cy.background().func()` : works for the background
 * `eles.func()` : works for one or more elements (nodes and edges)
  * `ele.func()` : works only for a single element (node or edge)
  * `nodes.func()` : works only for one or more nodes
   * `node.func()` : works only for a single node
  * `edges.func()` : works only for one or more edges
   * `edge.func()` : works only for a single edge
