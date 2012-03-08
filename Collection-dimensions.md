# node.dimensions()

Get the model dimensions of the node.

> ## node.dimensions()
> Gets the [dimensions object](DimensionsObject) for the node  
>
> ## node.dimensions( dimension )
> Gets the value of the specified dimension for the node  
>
> **dimension** : The name of the dimension to get

## Details

It is important to note that the dimensions in use are dependent on the renderer being used.  The default SVG renderer uses 2D Cartesian coordinates, so `height` and `width` are defined.

If no arguments are specified, a [dimensions object](DimensionsObject) is returned.

## Examples

Get all dimensions for `n1`:

```js
var dims = cy.nodes("#n1").dimensions(); // e.g. { height: 10, width: 15 }
```

Get width for `n1`:

```js
var width = cy.nodes("#n1").dimensions("width"); // e.g. 15