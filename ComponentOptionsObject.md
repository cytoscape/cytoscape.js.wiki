# The component options object

## Description

A component options object is a key-value map containing options for a component of Cytoscape Web, such as a layout or a renderer.  For any component options object, there is a single mandatory field &mdash; the `options.name` field.

For example:

```js
var options = {
  name: "foo", // the name field is mandatory
  bar: "baz",
  hi: "ho",
  lets: "go"
};
```

Note the above is just an example; it isn't for any existing component.

The `options.name` field is the identifier which indicates the particular component to use.  The types of component options objects are detailed in the sections that follow.

Only components that are included with the default distribution of Cytoscape Web are included here.  Refer to the documentation and source code of third party layouts, renderers, exporters, and the like.

## Layouts

* [Null layout](NullLayout)
* [Grid layout](GridLayout)
* [Random layout](RandomLayout)
* [Preset layout](PresetLayout)
* [Arbor (force-directed) layout](ArborLayout)
* [Springy (force-directed) layout](SpringyLayout)

## Renderers

* [SVG renderer](SVGRenderer)

## Exporters

* [SVG exporter](SVGExporter)
* [JSON exporter](JSONExporter)