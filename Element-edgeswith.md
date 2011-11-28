# node.edgesWith()

Get the edges between this node and another, specified node.

> ## node.edgesWith( otherNode )
> * **otherNode** : The node or collection of nodes to find connected edges for

## Details

This function returns all edges between `node` and `otherNode`, regardless of direction.  In general, this function returns edges between any node in `node` and any node in `otherNode`, where `node` and `otherNode` may be collections containing nodes.

## Examples

```js
//                  =e1=>
// assume graph  n1 =e2=> n2
//                  <=e3=

cy.node("n1").edgesWith( cy.node("n2") ); // (e1, e2, e3)
```