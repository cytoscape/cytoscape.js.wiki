# nodes.unlock()

Unlock the nodes so they are moveable.

> ## nodes.unlock()
> Unlocks the nodes

## Details

This function makes it so a node can be moved by the user or programmatically.  You can use this function (or equivalently, the `locked` initialisation field for [element objects](ElementObject)) to make completely static graphs.

## Examples

```js
cy.nodes(":locked").unlock(); // unlock all locked nodes
```