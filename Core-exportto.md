# cy.exportTo()

Export the graph to a particular format.

> ## cy.exportTo( options )
> * **options** : An [options object](ExtensionOptionsObject), required fields depend on the exporter specified in `options.name`

## Details

This function returns the graph in the format specified.

## Examples

Export the graph to a SVG file:

```js
var svgFileContents = cy.exportTo({
  name: "svg"
});
```
