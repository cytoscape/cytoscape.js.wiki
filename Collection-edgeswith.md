# nodes.edgesWith()

Get the edges between two sets of nodes.

> ## nodes.edgesWith( otherNodes )
> Gets edges between nodes in the collection and `otherNodes`  
> **otherNodes** : The node or collection of nodes to find connected edges for
> 
> ## nodes.edgesWith( selector )
> Gets edges between nodes in the collection and nodes matching the selector  
> **selector** : Nodes matching this selector will be used to find edges

## Details

This function returns all edges between `nodes` and `otherNodes`, regardless of direction.  In general, this function returns edges between any node in `nodes` and any node in `otherNodes`, where `nodes` and `otherNodes` may be collections containing nodes.

## Examples

```js
//                  =e1=>
// assume graph  n1 =e2=> n2
//                  <=e3=

var n1 = cy.nodes("#n1");
var n2 = cy.nodes("#n2");

n1.edgesWith(n2); // (e1, e2, e3)
```