# Collection graph theory functions

## Iteration

### [eles.each()](Collection-each)
Call a callback function for each element in the collection.

### [eles.eq()](Collection-eq)
Get the element at a particular index in the collection.

### [eles.size()](Collection-size)
Get the number of elements in the collection.

### [eles.slice()](Collection-slice)
Get a subset of the collection between two indices.

### [eles.toArray()](Collection-toArray)
Put the elements of the collection in an array.

### [eles.empty()](Collection-empty)
Determine whether the collection is empty.

## Comparison

### [ele.same()](Element-same)
Determine whether this element is the same as another, specified element.

### [eles.allSame()](Collection-allSame)
Determine whether this collection contains exactly the same elements as another collection.

### [eles.anySame()](Collection-anySame)
Determine whether this collection contains any of the same elements as another collection.

### [eles.is()](Collection-is)
Determine whether any element in this collection matches a selector.

### [eles.allAre()](Collection-allAre)
Determine whether all elements in the collection match a selector.

### [eles.allAreNeighbors()](Collection-allAreNeighbors)
Determine whether everything in the specified collection is in the neighborhood of the collection.


## Traversing

### [eles.not()](Collection-not)
Get a new collection without some specified elements.

### [eles.closedNeighborhood()](Collection-neighborhood)
Get the closed neighbourhood of the collection.

### [eles.openNeighborhood()](Collection-neighborhood)
Get the open neighbourhood of the collection.

### [eles.neighborhood()](Collection-neighborhood)
Get the (implicitly open) neighbourhood of the collection.

### [eles.edges()](Collection-edges)
Get the edges in the collection matching an optional selector.

### [eles.nodes()](Collection-nodes)
Get the nodes in the collection matching an optional selector.

### [eles.filter()](Collection-filter)
Get elements that match a specified filter function or selector.


## Edge traversing

### [edges.connectedNodes()](Collection-connectedNodes)
Get the nodes connected to the edges in the collection.

### [edge.source()](Collection-source)
Get the source nodes connected to the edges in the collection.

### [edge.target()](Collection-target)
Get the target node connected to the edges in the collection.

### [edges.parallelEdges()](Collection-parallelEdges)
Get all edges in the graph also between the nodes of any of the edges in the collection.

### [edges.codirectedEdges()](Collection-codirectedEdges)
Get parallel edges with the same direction as the edges in the collection.


## Node traversing

### [nodes.edgesWith()](Collection-edgesWith)
Get the edges between two sets of nodes.

### [nodes.edgesTo()](Collection-edgesTo)
Get the edges from this set of nodes to another set of nodes.


## Degree

### [node.degree()](Collection-degree)
Get the degree of the nodes in the collection, the number of edge connections each node has.

### [node.indegree()](Collection-degree)
Get the indegree of the nodes in the collection, the number of incoming edge connections each node has.

### [node.outdegree()](Collection-degree)
Get the outdegree of the nodes in the collection, the number of outgoing edge connections each node has.

### [nodes.totalDegree()](Collection-degree)
Get the total degree of the nodes in the collection, equal to the number of edge connections the nodes have in total.

### [nodes.minDegree()](Collection-degree)
Get the minimum degree of the nodes in the collection.

### [nodes.maxDegree()](Collection-degree)
Get the maximum degree of the nodes in the collection.

### [nodes.minIndegree()](Collection-degree)
Get the minimum indegree of the nodes in the collection.

### [nodes.maxIndegree()](Collection-degree)
Get the maximum indegree of the nodes in the collection.

### [nodes.minOutdegree()](Collection-degree)
Get the minimum outdegree of the nodes in the collection.

### [nodes.maxOutdegree()](Collection-degree)
Get the maximum outdegree of the nodes in the collection.