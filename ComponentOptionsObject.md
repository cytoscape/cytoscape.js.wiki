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

The `options.name` field is the identifier which indicates the particular component to use.  The types of component options objects are detailed in the sections that follow.

Only components that are included with the default distribution of Cytoscape Web are included here.  Refer to the documentation and source code of third party layouts, renderers, exporters, and the like.

## Layouts

* [Null layout](NullLayout) : `options.name = "null"`
* [Grid layout](GridLayout) : `options.name = "grid"`
* [Random layout](RandomLayout) : `options.name = "random"`
* [Preset layout](PresetLayout) : `options.name = "preset"`
* [Arbor (force-directed) layout](ArborLayout) : `options.name = "arbor"`
* [Springy (force-directed) layout](SpringyLayout) : `options.name = "springy"`