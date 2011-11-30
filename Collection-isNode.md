# ele.isNode()

Get whether the element is a node.

> ## ele.isNode()
> Gets whether the element is a node

## Details

If more than one element is in the collection this function is called on, whether the first element in the collection is a node is returned.

## Examples

```js
var isItANode = cy.nodes("#n1").isNode(); // true
```