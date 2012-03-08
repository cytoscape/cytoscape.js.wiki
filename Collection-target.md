# edge.target()

Get the target node connected to this edge.

> ## edge.target()
> Gets the target node of the edge

## Details

This function returns the target element (i.e. target node) connected to the edge.

## Example

```js
// assume graph n1 =e1=> n2 =e2=> n3

cy.edges("#e1").target(); // n2
```