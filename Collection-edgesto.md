# node.edgesTo()

Get the edges between this node and another, specified node, in that direction.

> ## node.edgesTo( otherNode )
> * **otherNode** : The node or collection of nodes to find connected edges for

## Details

This function returns all edges between `node` and `otherNode`, in that direction (i.e. `source == node` and `target == otherNode`).  In general, this function returns edges from any node in `node` to any node in `otherNode`, where `node` and `otherNode` may be collections containing nodes.

## Examples

```js
//                  =e1=>
// assume graph  n1 =e2=> n2
//                  <=e3=

var n1 = cy.nodes("#n1");
var n2 = cy.nodes("#n2");

n1.edgesTo(n2); // (e1, e2)
```