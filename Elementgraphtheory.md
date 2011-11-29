# Element graph theory functions

## Elements

### [ele.collection()](Element-collection)
Make a collection from the element.

### [ele.same()](Element-same)
Determine whether this element is the same as another, specified element.

### [ele.is()](Element-is)
Determine whether the elements in this collection match a selector.

### [ele.allAreNeighbors()](Element-allAreNeighbors)
Determine whether everything in the specified collection is in the neighborhood of the element.

### [ele.closedNeighborhood()](Element-closedNeighborhood)
Get the closed neighbourhood of the element.

### [ele.openNeighborhood()](Element-openNeighborhood)
Get the open neighbourhood of the element.

### [ele.neighborhood()](Element-openNeighborhood)
Get the (implicitly open) neighbourhood of the element.


## Edges

### [edge.connectedNodes()](Element-connectedNodes)
Get the nodes connected to the edge.

### [edge.source()](Element-source)
Get the source node connected to this edge.

### [edge.target()](Element-target)
Get the target node connected to this edge.

### [edge.parallelEdges()](Element-parallelEdges)
Get all edges in the graph also between the nodes of this edge.

### [edge.codirectedEdges()](Element-codirectedEdges)
Get parallel edges with the same direction as this edge.

## Nodes

### [node.edgesWith()](Element-edgesWith)
Get the edges between this node and another, specified node.

### [node.edgesTo()](Element-edgesTo)
Get the edges between this node and another, specified node, in that direction.

### [node.degree()](Element-degree)
Get the degree of the node, the number of edge connections it has.

### [node.indegree()](Element-indegree)
Get the indegree of the node, the number of incoming edge connections it has.

### [node.outdegree()](Element-outdegree)
Get the outdegree of the node, the number of outgoing edge connections it has.