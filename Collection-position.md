# node.position()

Get or set the position of the node.

> ## node.position()
> Gets the [position object](PositionObject) of the node
> 
> ## node.position( dimension )
> Gets the value of the specified dimension for the node 
> 
> **dimension** : The name of the position dimension to get for the node
>
> ## nodes.position( dimension, value )
> Sets the value of the specified dimension for all nodes in the collection  
>
> **dimension** : The name of the position dimension to set for the nodes  
> **value** : The value to set to the position dimension for the nodes
> 
> ## nodes.position( positionObj )
> Sets the position of all nodes in the collection to the specified position
>  
> **positionObj** : A [position object](PositionObject) with position dimensions to update for the nodes

## Details

It is important to note that the contents of the position object depend entirely on the renderer being used.  A renderer could use polar coordinates, for example.  However, the default SVG renderer uses 2D Cartesian coordinates, e.g. (x, y).

It is also important to note that the position denotes the position of nodes in the model.  It **does not** denote the position of nodes on the screen as per [`node.renderedPosition()`](Element-renderedPosition).

When getting position with `node.position()` for a collection, the position of the first node in the collection is returned.

`node.position()` works only for nodes.  Edges do not have a position.

## Examples

Get the whole position object:

```js
cy.nodes("#n1").position(); // e.g. { x: 100, y: 200 }
```

Get the `x` coordinate:

```js
cy.nodes("#n1").position("x"); // e.g. 100
```

Set the `x` coordinate:

```js
cy.nodes("#n1").position("x", 100);
```

Set the `x` and `y` coordinates via an object:

```js
cy.nodes("#n1").position({
  x: 100,
  y: 200
});
```