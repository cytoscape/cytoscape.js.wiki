# Architecture

## Introduction

Cytoscape Web uses an event-driven model with a core API.  The core has several extensions, each of which is notified of events by the core, as needed.  Extensions modify the elements in the graph and notify the core of any changes.

The client application accesses Cytoscape Web solely through the [core API](Core).  Clients do not access extensions directly, apart from the case where a client wishes to write his own custom extension.

The following diagram summarises the extensions of Cytoscape Web, which are discussed in further detail in the following sections.

![The architecture of Cytoscape Web](https://github.com/Cytoweb/cytoscapeweb/raw/master/doc/arch.png)

## The renderer

The renderer has a number of responsibilities, including

 * providing functions related to rendered style values,
 * drawing the graph on the screen based on the current state of the graph data in the core, and
 * hooking to user events and modifying the graph as appropriate.

To learn how to write a renderer, please see the [renderer specification](Renderer).

## The layout

A layout modifies the positions of nodes in the graph.  A layout has number of options, which are specific to the particular layout.

Layouts may be blocking if they are fast &mdash; meaning you can execute your code to run after the layout on the line following the layout call.  Layouts may also be continuous, in which case, callback functions are provided to know when the layout finishes.

It is important to note that a renderer and a layout must have compatible coordinates in order for them to work together.  Otherwise, the layout doesn't modify meaningful dimensions in the [position object](PositionObject).

To learn how to write a layout, please see the [layout specification](Layout).

## The exporter

An exporter is a component that allows Cytoscape Web to return the graph in special formats, such as SVG.  An exporter may be tied to a particular renderer, as is the case with the SVG exporter.  Generally, exporters are used only for formats strongly tied to the client side.  Almost all of the time, you should be using the native JSON format.

To learn how to write an exporter, please see the [exporter specification](Exporter).

## Core extensions

Functions can be added to the core, functioning as an extension.  To learn how to write a core extension, please see the [core extension specification](CoreExtension).

## Collection extensions

Functions can be added to [element collections](Collection).  To learn how to write a collection extension, please see the [collection extension specification](CollectionExtension).