# Architecture

## Introduction

Cytoscape Web uses an event-driven model with a core API.  The core has several components, each of which is notified of events by the core, as needed.  Components modify the elements in the graph and notify the core of any changes.

The client application accesses Cytoscape Web solely through the [core API](Core).  Clients do not access components directly, apart from the case where a client wishes to write his own, custom component.

The following diagram summarises the components of Cytoscape Web, which are discussed in further detail in the following sections.

![The architecture of Cytoscape Web](https://github.com/Cytoweb/cytoscapeweb/raw/master/doc/arch.png)

## The renderer