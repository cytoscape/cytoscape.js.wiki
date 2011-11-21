# Collection graph theory functions

## Elements

### [col.collection()](Element-collection)
Make a collection from the collection.

### [col.same()](Element-same)
Determine whether this element is the same as another, specified element.

### [col.allAreNeighbors()](Element-allAreNeighbors)
Determine whether everything in the specified collection is in the neighborhood of the collection.

### [col.closedNeighborhood()](Element-closedNeighborhood)
Get the closed neighbourhood of the collection.

### [col.openNeighborhood()](Element-openNeighborhood)
Get the open neighbourhood of the collection.

### [col.neighborhood()](Element-openNeighborhood)
Get the (implicitly open) neighbourhood of the collection.


## Edges

### [edges.connectedNodes()](Element-connectedNodes)
Get the nodes connected to the edges in the collection.

### [edges.source()](Element-source)
Get the source nodes connected to the edges in the collection.

### [edges.target()](Element-target)
Get the target node connected to the edges in the collection.

### [edges.parallelEdges()](Element-parallelEdges)
Get all edges in the graph also between the nodes of any of the edges in the collection.


## Nodes

### [nodes.edgesWith()](Element-edgesWith)
Get the edges between the nodes in the collection and another, specified node.

### [nodes.degree()](Element-degree)
Get the degree of the nodes in the collection, the number of edge connections each node has.

### [nodes.indegree()](Element-indegree)
Get the indegree of the nodes in the collection, the number of incoming edge connections each node has.

### [nodes.outdegree()](Element-outdegree)
Get the outdegree of the nodes in the collection, the number of outgoing edge connections each node has.