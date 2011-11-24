# node.grabbed()

Get whether a node is currently grabbed, meaning the user is moving the node.

> ## node.grabbed()

## Details

Returns true if and only if the user has grabbed hold of the node in question.

## Examples

```js
var isUserGrabbingN1 = cy.node("n1").grabbed();
```