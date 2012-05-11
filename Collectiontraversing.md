# Collection traversing & iteration

## Iteration

### [eles.each()](Collection-each)
Call a callback function for each element in the collection.

### [eles.eq()](Collection-eq)
Get the element at a particular index in the collection.

### [eles.size()](Collection-size)
Get the number of elements in the collection.

### [eles.empty()](Collection-empty)
Determine whether the collection is empty.

### [eles.nonempty()](Collection-nonempty)
Determines whether the collection is nonempty.

### [eles.slice()](Collection-slice)
Get a subset of the collection between two indices.

### [eles.toArray()](Collection-toArray)
Put the elements of the collection in an array.

## Traversing

### [eles.add()](Collection-add)
Add two collections together to get their union.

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

### [eles.intersect()](Collection-intersect)
Get the intersection of two collections.

## Edge traversing

### [edges.connectedNodes()](Collection-connectedNodes)
Get the nodes connected to the edges in the collection.

### [edges.source()](Collection-source)
Get the source nodes connected to the edges in the collection.

### [edges.target()](Collection-target)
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