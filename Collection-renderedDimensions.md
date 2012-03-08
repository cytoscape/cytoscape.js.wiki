# node.renderedDimensions()

Get the rendered (i.e. on-screen) dimensions of the node.

> ## node.renderedDimensions()
> Get the dimensions for this node
>
> ## node.renderedDimensions( dimension )
> Get the value of the specified dimension for the node  
>
> **dimension** The name of the dimension to get

## Details

It is important to note that the dimensions in use are dependent on the renderer being used.  The default SVG renderer uses 2D Cartesian coordinates, so `height` and `width` are defined.

If no arguments are specified, a key-value object is returned containing the dimension names as keys.

## Examples

Get all rendered dimensions for `n1`:

```js
var dims = cy.nodes("#n1").renderedDimensions(); // e.g. { height: 10, width: 15 }
```

Get rendered width for `n1`:

```js
var width = cy.nodes("#n1").renderedDimensions("width"); // e.g. 15