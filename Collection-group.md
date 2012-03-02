# ele.group()

Get the group string for the element.

> ## ele.group()
> Get the group string for the element.

## Details

The group string specifies the type of an element.  Because [collections](Collection) contain both nodes and edges, a mechanism is needed to discriminate type.  You may find useful [`ele.isNode()`](Collection-isNode) and [`ele.isEdge()`](Collection-isEdge) so you don't have to compare to group strings repetitively in your code.

For a node, `nodes` is returned.  For an edge, `edges` is returned.  If there is more than one element in the collection, the group string for the first element in the collection is returned.

## Examples

```js
// get group of node `n1`
var group = cy.nodes("#n1").group(); // "nodes"
```