# Layout object

## Description

The layout object provides a mechanism for passing options to a layout run on Cytoscape Web.  A layout object looks like this:

```js
var layoutObj = {
  name: "arbor",
  fit: false
  // and so on
};
```

The most important field to note here is `layoutObj.name`.  The `name` field specifies which layout is to be run.  All other options are dependent on the layout specified.  Please refer to the layouts below.

## Layouts included with Cytoscape Web

These layouts are included with Cytoscape Web.  For third-party layouts, please refer to their respective documentation.

* [Null layout](NullLayout)
* [Grid layout](GridLayout)
* [Random layout](RandomLayout)
* [Preset layout](PresetLayout)
* [Arbor (force-directed) layout](ArborLayout)
* [Springy (force-directed) layout](SpringyLayout)