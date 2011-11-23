# nodes.position()

Get or set the position of an element or a collection.

> ## nodes.position()
> 
> ## nodes.position( key )
> * **key** : The name of the position dimension to get
>
> ## nodes.position( key, value )
> * **key** : The name of the position dimension to set
> * **value** : The value to set to the position dimension
> 
> ## nodes.position( obj )
> * **obj** : A key-value object with position dimensions to update

## Details

It is important to note that the contents of the position object depend entirely on the renderer being used.  A renderer could use polar coordinates, for example.  However, the default SVG renderer uses 2D Cartesian coordinates, e.g. (x, y).

It is also important to note that the position denotes the position of nodes in the model.  It **does not** denote the position of nodes on the screen as per [`nodes.renderedPosition()`](Element-renderedPosition).

When getting position with `eles.position()` for a collection, an index-aligned array of position objects is returned such that `col.position()[i] == col[i].position()`.

`eles.position()` works only for nodes.  Edges do not have a position.

## Examples

Get the whole position object:

```js
cy.node("n1").position(); // e.g. { x: 100, y: 200 }
```

Get the `x` coordinate:

```js
cy.node("n1").position("x"); // e.g. 100
```

Set the `x` coordinate:

```js
cy.node("n1").position("x", 100);
```

Set the `x` and `y` coordinates via an object:

```js
cy.node("n1").position({
  x: 100,
  y: 200
});
```