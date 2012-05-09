# eles.add()
Add two collections together to get their union.

> ## eles.add( otherEles )
> Returns a collection that is the union of `eles` and `otherEles`  
> **otherEles** : The collection to join with the current one

## Details

This function makes a collection that has all elements from two collections.  Each element appears only once in the resultant collection.

## Examples

```js
var nodes = cy.$("node");
var edges = cy.$("edge");
var nodesAndEdges = nodes.add( edges );
```