# node.degree() et al

> ## node.degree()
> Get the degree of the element
>
> ## nodes.minDegree()
> Get the minimum degree of the nodes in the collection
> 
> ## nodes.maxDegree()
> Get the maximum degree of the nodes in the collection
> 
> ## node.indegree()
> Get the indegree of the element
> 
> ## nodes.minIndegree()
> Get the minimum indegree of the nodes in the collection
> 
> ## nodes.maxIndegree()
> Get the maximum indegree of the nodes in the collection
> 
> ## node.outdegree()
> Get the outdegree of the element
> 
> ## nodes.minOutdegree()
> Get the minimum outdegree of the nodes in the collection
> 
> ## nodes.maxOutdegree()
> Get the maximum outdegree of the nodes in the collection
> 
> ## nodes.totalDegree()
> Get the total degree of the nodes in the collection


## Details

**Degree** : For a node, the degree is the number of edge connections it has.  Each time a node is referenced as `source` or `target` of an edge in the graph counts as an edge connection.

**Indegree** : For a node, the indegree is the number of incoming edge connections it has.  Each time a node is referred to as `target` of an edge in the graph counts as an incoming edge connection.

**Outdegree** : For a node, the outdegree is the number of outgoing edge connections it has.  Each time a node is referred to as `source` of an edge in the graph counts as an outgoing edge connection.

**Total degree** : For a set of nodes, the the total degree is the total number of edge connections to nodes in the set.