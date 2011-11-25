# node.ungrabify()

Make a node ungrabbable, meaning the user can not move the node.

> ## node.ungrabify()

## Details

This function is useful for making nodes non-interactive for users but still allowing layouts and your code to move nodes around.

## Examples

```js
cy.nodes().ungrabify(); // all nodes can't be grabbed
```