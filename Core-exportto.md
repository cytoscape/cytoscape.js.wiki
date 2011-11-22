# cy.exportTo()

Export the graph to a particular format.

> ## cy.exportTo( exportObject )
> * **exportObject** : An [export options object](ExportOptions), required fields depend on the exporter specified in `exportObject.name`

## Examples

Export the graph to a SVG file:

```js
var svgFileContents = cy.exportTo({
  name: "svg"
});
```
