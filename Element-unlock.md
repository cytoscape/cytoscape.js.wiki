# node.unlock();

Unlock a node so it is moveable.

> ## node.unlock()

## Details

This function makes it so a node can be moved by the user or programmatically.  You can use this function (or equivalently, the `locked` initialisation field for [element objects](ElementObject)) to make completely static graphs.

## Examples

```js
cy.nodes(":locked").unlock(); // unlock all locked nodes
```