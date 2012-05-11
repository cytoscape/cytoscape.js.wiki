# nodes.edgesTo()

Get the edges from this set of nodes to another set of nodes.

> ## nodes.edgesTo( otherNodes )
> Gets edges from any node in the collection to nodes in `otherNodes`  
> **otherNodes** : The node or collection of nodes to find connected edges for
>
> ## nodes.edgesTo( selector )
> Gets edges from any node in the collection to nodes matching the specified selector  
> **selector** : Nodes matching this selector are used to find edges

## Details

This function returns all edges between `nodes` and `otherNodes`, in that direction (i.e. `source == node` and `target == otherNode`).  In general, this function returns edges from any node in `nodes` to any node in `otherNodes`, where `nodes` and `otherNodes` may be collections containing nodes.

## Examples

```js
//                  =e1=>
// assume graph  n1 =e2=> n2
//                  <=e3=

var n1 = cy.nodes("#n1");
var n2 = cy.nodes("#n2");

n1.edgesTo(n2); // (e1, e2)
```