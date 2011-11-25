# node.unlock();

Unlock a node so it is moveable.

> ## node.unlock()

## Details

This function makes it so a node can be moved by the user or programmatically.  Use this function for non-interactive graphs where you still want to programmatically move the nodes:

```js
cy.nodes().unlock(); // unlock the nodes temporarily
cy.node("n1").position({ x: 100, y: 200 }); // move node n1
cy.nodes().lock(); // lock the nodes 
```

## Examples

```js
cy.nodes(":locked").unlock(); // unlock all locked nodes
```