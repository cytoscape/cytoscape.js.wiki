# nodes.ungrabify()

Make the nodes ungrabbable, meaning the user can not move the nodes.

> ## nodes.ungrabify()
> Makes the nodes ungrabbable

## Details

This function is useful for making nodes non-interactive for users but still allowing layouts and your code to move nodes around.

## Examples

Make all nodes ungrabbable:

```js
cy.nodes().ungrabify(); // all nodes can't be grabbed
```

Make currently selected nodes ungrabbable:

```js
cy.nodes(":selected").ungrabify();
```