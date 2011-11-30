# nodes.grabify()

Make the nodes grabbable, meaning the user can move the nodes.

> ## nodes.grabify()
> Makes the nodes grabbable

## Details

Use this function to make ungrabbable nodes grabbable so the user can move nodes around.

## Examples

Make all nodes grabbable:

```js
cy.nodes().grabify(); // make all nodes grabbable
```

Make selected nodes grabbable:

```js
cy.nodes(":selected").grabbable();
```