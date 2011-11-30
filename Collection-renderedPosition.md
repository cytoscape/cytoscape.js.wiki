# node.renderedPosition()

Get the rendered position (i.e. on-screen position relative to the Cytoscape Web container) of a node or a collection of nodes.

> ## node.renderedPosition()
> Gets the [position object](PostionObject) for this node
> 
> ## node.renderedPosition( dimension )
> **dimension** : The name of the dimension value to get (e.g. `"x"`)

## Details

This function returns a [position object](PositionObject) if no arguments are specified.

Note that this function returns the rendered position rather than the model position.  For the model position, see [`node.position()`](Element-position).  This function is useful for positioning things on-screen relative to a node.

For collections, the rendered position of the first element in the collection is returned.

## Examples

Get the object:

```js
cy.nodes("#n1").renderedPosition(); // e.g. { x: 125, y: 225 }
```

Get the `x` dimension:

```js
cy.nodes("#n1").renderedPosition("x"); // e.g. 125
```