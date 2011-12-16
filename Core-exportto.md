# cy.exportTo()

Export the graph to a particular format.

> ## cy.exportTo( options )
> * **options** : An [options object](ComponentOptionsObject), required fields depend on the exporter specified in `options.name`

## Examples

Export the graph to a SVG file:

```js
var svgFileContents = cy.exportTo({
  name: "svg"
});
```
