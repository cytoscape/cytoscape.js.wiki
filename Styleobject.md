# Style object


## Description

The style object is used to describe the visual style used by the renderer.  You use this object to provide rules for the style of your graph. 

The format of the object varies from renderer to renderer.  The format of the SVG renderer's style object is described below.


## SVG renderer style object format

The basic structure of the style object for the SVG renderer is as follows.

```js
var styleObj = {
  global: { /* ... */ }
  selectors: {
    "node": {
      fillColor: "#888"
      // and so on
    },
    "node:selected": {
       borderColor: "blue"
       // and so on
    },
    // you'd probably have more selectors defined
  }
};
```

### Types of properties

The properties in the sections that follow are annotated with their associated types.  Those types are described below.

_number_ : A non-negative number

_percent_ : A number between `0` and `1` inclusive

_colour_ : A valid CSS colour in a string (e.g. `"red"`, `"rgba(255, 0, 0, 0.5)"`, `"#f00"`, `"#ff0000"`, et cetera)

_stroke_ : A stroke style string (one of `"solid"`, `"dot"`, `"longdash"`, or `"dash"`)

_nodeshape_ : A node shape string (one of `"ellipse"`, `"rectangle"`, `"roundrectangle"`, or `"triangle"`)

_cursor_ : A valid CSS cursor string (e.g. `"grabbing"`, `"pointer"`, `"default"`, et cetera)

_visibility_ : A valid CSS visibility string (e.g. `"visible"` or `"hidden"`)

_valign_ : A vertical alignment string (one of `"top"`, `"bottom"`, or `"middle"`.

### global
Contains global visual styles, such as the selection colour.  The list of properties available to set is as follows:

* **panCursor** : The cursor used when panning
* **selectionFillColor** : _colour_ : The fill colour of the selection rectangle
* **selectionOpacity** : _percent_ : The fill opacity of the selection rectangle
* **selectionBorderColor** : _colour_ : The border colour of the selection rectangle
* **selectionBorderWidth** : _number_ : The thickness of the border of the selection rectangle

### selectors
Contains a map of [selectors](Selector).  Each selector maps to an object describing the visual style corresponding to that selector.  The list of available properties is as follows:

* **fillColor** : _colour_ : The fill colour of nodes
* **fillOpacity** : _percent_ : The fill opacity of nodes
* **borderColor** : _colour_ : The colour of node borders
* **borderOpacity** : _percent_ : The opacity of node borders
* **borderWidth** : _number_ : The thickness of node borders (a border is positioned on the centre of a node's outer shape edge)
* **borderStyle** : _stroke_ : The stroke style of node borders
* **height** : _number_ : The height of nodes
* **width** : _number_ : The width of nodes
* **shape** : _nodeshape_ : The shape of nodes
* **cursor** : _cursor_ : The cursor shown when put on top of the element
* **visibility** : _visibility_ : Whether the element is visible or hidden
* **labelValign** : 