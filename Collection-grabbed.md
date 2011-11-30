# node.grabbed()

Get whether a node is currently grabbed, meaning the user is moving the node.

> ## node.grabbed()
> Gets whether the node is currently being grabbed

## Details

Returns true if and only if the user has grabbed hold of the node in question.

If called on a collection, this function returns whether the first element in the collection is grabbed.

## Examples

```js
var isUserGrabbingN1 = cy.nodes("#n1").grabbed();
```