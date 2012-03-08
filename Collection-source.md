# edge.source()

Get the source node connected to this edge.

> ## edge.source()
> Gets the source node of the edge 

## Details

This function returns the source element (i.e. source node) connected to the edge.

## Example

```js
// assume graph n1 =e1=> n2 =e2=> n3

cy.edges("#e1").source(); // n1
```