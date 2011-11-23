# The core Cytoscape Web object

## Introduction

This is the documentation for the core Cytoscape Web object, referred to throughout this documentation as `cy` (i.e. `var cy = ...`), as "the core object", or simply as "the core".

There are several types that different functions can be executed on, and the variable names used to denote these types in the documentation are outlined below.

 * `ele.func()` : works for any [element](Element) or [collection](Collection)
 * `node.func()` : only works for a node [element](Element) or a [collection](Collection) of nodes
 * `nodes.func()` : only works for a [collection](Collection) of nodes
 * `edge.func()` : only works for an edge [element](Element) or a [collection](Collection) of edges
 * `edges.func()` : only works for a [collection](Collection) of edges
 * `col.func()` : works only for a [collection of elements](Collection) (can have edges and nodes)
 * `cy.func()` : works for the [core](Core)
 * `cy.background().func()` : works for the background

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