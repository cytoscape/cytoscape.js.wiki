# The core Cytoscape Web object

## Introduction

This is the documentation for the core Cytoscape Web object, referred to throughout this documentation as `cy` (i.e. `var cy = ...`) or simply &amp;quot;the core object&amp;quot;.  In addition, there are a few objects that are integral to using Cytoscape Web:

 * [Element](Element): a node or an edge
 * [Collection](Collection): a set of elements
 * [Selector](Selector): a string used to select elements in the graph

## Core API documentation

The core object is your interface to the Cytoscape Web visualisation.  It is your entry point to Cytoscape Web:  All of Cytoscape Web&amp;#39;s features are accessed through this object.

The core object has a number of functions, which are detailed in the categories below.

 * [Initialisation](Initialisation): creating an instance of Cytoscape Web
 * [Viewport manipulation](Viewport): manipulating the view of the nodes and edges (e.g. panning and zooming)
 * [Graph manipulation](Graph): accessing, loading, adding, and removing [elements](wiki/Element) from the graph
 * [Events](Events): handling events
 * [Extensions](Extensions): Extensions to the core, including layouts, styling, and exporting