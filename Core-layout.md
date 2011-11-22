# cy.layout()

Apply a layout to the graph.

> ## cy.layout( layoutOptions )
> * **layoutOptions** : A [layout options object](LayoutOptions), required fields depend on the layout specified in `layoutOptions.name`

## Details

A layout may not work if it is not designed for the coordinates supported by the renderer.  All layouts that come with Cytoscape Web work with the default SVG renderer:  They all use 2D Cartesian coordinates (x, y).

## Examples

Call the random layout:

```js
cy.layout({
  name: "random"
});
```

