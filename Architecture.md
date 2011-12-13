# Architecture

Cytoscape Web uses an event-driven model with a core API.  The core has several components, each of which is notified of events by the core, as needed.  Components modify the elements in the graph and notify the core of any changes.

The client application accesses Cytoscape Web solely through the [core API](Core).  Clients do not access components directly, apart from the case where a client wishes to write his own, custom component.

