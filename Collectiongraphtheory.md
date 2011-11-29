# Collection graph theory functions

## Elements

### [ele.collection()](Element-collection)
Make a collection from the collection.

### [ele.same()](Element-same)
Determine whether this element is the same as another, specified element.

### [col.allSame()](Collection-allSame)
Determine whether this collection contains exactly the same elements as another collection.

### [col.anySame()](Collection-anySame)
Determine whether this collection contains any of the same elements as another collection.

### [ele.is()](Element-is)
Determine whether the elements in this collection match a selector.

### [col.not()](Collection-not)
Get a collection without a set of specified elements, or get a collection that does not match a specified selector.

### [col.allAre()](Collection-allAre)
Determine whether this collection contains any of the same elements as another collection.

### [col.allAreNeighbors()](Element-allAreNeighbors)
Determine whether everything in the specified collection is in the neighborhood of the collection.

### [ele.closedNeighborhood()](Element-closedNeighborhood)
Get the closed neighbourhood of the collection.

### [ele.openNeighborhood()](Element-openNeighborhood)
Get the open neighbourhood of the collection.

### [ele.neighborhood()](Element-openNeighborhood)
Get the (implicitly open) neighbourhood of the collection.

### [col.edges()](Collection-edges)
Get the edges in the collection matching an optional selector.

### [col.nodes()](Collection-nodes)
Get the nodes in the collection matching an optional selector.

### [col.filter()](Collection-filter)
Get elements that match a specified filter function or selector.

### [col.each()](Collection-each)
Call a callback function for each element in the collection.

### [col.eq()](Collection-eq)
Get the element at a particular index in the collection.

### [col.size()](Collection-size)
Get the number of elements in the collection.

### [col.slice()](Collection-slice)
Get the elements between the ith and jth index in the collection.

### [col.toArray()](Collection-toArray)
Convert the collection to an array of elements.



## Edges

### [edge.connectedNodes()](Element-connectedNodes)
Get the nodes connected to the edges in the collection.

### [edge.source()](Element-source)
Get the source nodes connected to the edges in the collection.

### [edge.target()](Element-target)
Get the target node connected to the edges in the collection.

### [edge.parallelEdges()](Element-parallelEdges)
Get all edges in the graph also between the nodes of any of the edges in the collection.

### [edge.codirectedEdges()](Element-codirectedEdges)
Get parallel edges with the same direction as the edges in the collection.

## Nodes

### [node.edgesWith()](Element-edgesWith)
Get the edges between the nodes in the collection and another, specified node.

### [node.edgesTo()](Element-edgesTo)
Get the edges between this node and another, specified node, in that direction.

### [node.degree()](Element-degree)
Get the degree of the nodes in the collection, the number of edge connections each node has.

### [node.indegree()](Element-indegree)
Get the indegree of the nodes in the collection, the number of incoming edge connections each node has.

### [node.outdegree()](Element-outdegree)
Get the outdegree of the nodes in the collection, the number of outgoing edge connections each node has.

### [node.totalDegree()](Collection-totalDegree)
Get the total degree of the nodes in the collection, equal to the number of edge connections the nodes have in total.