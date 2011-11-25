# node.lock()

Locks a node in place so it can not be moved.

> ## node.lock()

## Details

A node that is locked can not be grabbed by the user to be moved, nor can a locked node be moved programmatically or by running a layout.

To make a graph that is non-interactive, you can lock all nodes as they are added:

```js
cy.add( someArrayOfNodes );
cy.nodes().lock();
```

Alternatively, you could use the `locked` initialisation field in the [element object](ElementObject).

## Examples

```js
cy.nodes().lock(); // lock all nodes
```