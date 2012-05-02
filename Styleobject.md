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

The contents of `selectors` is a lot like CSS.  Each element is assigned its style from each matching selector style, in order.

### Types of properties

The properties in the sections that follow are annotated with their associated types.  Those types are described below.

_string_ : An arbitrary string

_number_ : A non-negative number

_percent_ : A number between `0` and `1` inclusive

_color_ : A valid CSS colour in a string (e.g. `"red"`, `"rgba(255, 0, 0, 0.5)"`, `"#f00"`, `"#ff0000"`, et cetera)

_stroke_ : A stroke style string (one of `"solid"`, `"dot"`, `"longdash"`, or `"dash"`)

_nodeshape_ : A node shape string (one of `"ellipse"`, `"rectangle"`, `"roundrectangle"`, or `"triangle"`)

_arrowshape_ : An arrow shape string (one of `"none"`, `"triangle"`, `"circle"`, `"square"`, `"tee"`, or `"diamond"`)

_cursor_ : A valid CSS cursor string (e.g. `"grabbing"`, `"pointer"`, `"default"`, et cetera)

_visibility_ : A valid CSS visibility string (e.g. `"visible"` or `"hidden"`)

_valign_ : A vertical alignment string (one of `"top"`, `"bottom"`, or `"middle"`

_halign_ : A horizontal alignment string (one of `"left"`, `"right"`, or `"middle"`)

_fontsize_ : A valid CSS font size string or plain number (e.g. `12`, `"14pt"`, `"inherit"`, et cetera)

_fontstyle_ : A valid CSS font style string

_fontdecoration_ : A valid CSS font decoration string

_fontvariant_ : A valid CSS font variant string

_fontfamily_ : A valid CSS font family string

_fontweight_ : A valid CSS font weight string


### Mappers

In place of a value, a mapper may be used.  A mapper allows for programatic property values within a selector in the style object.

```js
var styleObj = {

  ...

  selectors: {
    "node": {
      
      // example continuous mapper
      width: {
        defaultValue: 20,
        continuousMapper: {
          attr: {
            name: "weight", // the field in ele.data() to map to
            min: 0.2, // values below this are mapped to mapped.min; calculated automatically on undefined
            max: 0.8 // values above this are mapped to mapped.max; calculated automatically on undefined
          },
          mapped: {
            min: 10, // the min value of the visual property to map to
            max: 30 // the max value of the visual property to map to
          }
        }
      },
      
      // example passthrough mapper that maps ele.data("label") to labelText
      labelText: {
        defaultValue: "",
        passthroughMapper: "label" // field in ele.data() to map to
      },

      // example discrete mapper
      fillColor: {
        defaultValue: "grey",
        discreteMapper: {
          attr: "type", // field in ele.data() to map to
          mapped: {
            "foo": "red", // field value : visual property value
            "bar": "blue"
          }
        }
      }
    },

    ...

  }
};
```



### global
Contains global visual styles, such as the selection colour.  The list of properties available to set is as follows:

* **panCursor** : _cursor_ : The cursor used when panning
* **selectionFillColor** : _colour_ : The fill colour of the selection rectangle
* **selectionOpacity** : _percent_ : The fill opacity of the selection rectangle
* **selectionBorderColor** : _colour_ : The border colour of the selection rectangle
* **selectionBorderWidth** : _number_ : The thickness of the border of the selection rectangle

### selectors
Contains a map of [selectors](Selector).  Each selector maps to an object describing the visual style corresponding to that selector.  The list of available properties is as follows:

Nodes:

* **fillColor** : _color_ : The fill colour of a node
* **fillOpacity** : _percent_ : The fill opacity of a node
* **borderColor** : _color_ : The colour of node borders
* **borderOpacity** : _percent_ : The opacity of node borders
* **borderWidth** : _number_ : The thickness of node borders (a border is positioned on the centre of a node's outer shape edge)
* **borderStyle** : _stroke_ : The stroke style of node borders
* **height** : _number_ : The height of a node
* **width** : _number_ : The width of a node
* **shape** : _nodeshape_ : The shape of a node

Edges:

* **width** : _number_ : The width of a edge's line
* **style** : _stroke_ : The stroke style for an edge's line
* **lineColor** : _color_ : The colour of an edge's line
* **targetArrowColor** : _color_ : The colour of an edge's target arrow
* **targetArrowShape** : _arrowshape_ : The shape of an edge's target arrow
* **sourceArrowColor** : _color_ : The colour of an edge's source arrow
* **sourceArrowShape** : _arrowshape_ : The shape of an edge's source arrow

Both nodes & edges:

* **cursor** : _cursor_ : The cursor shown when put on top of the element
* **visibility** : _visibility_ : Whether the element is visible or hidden
* **labelValign** : _valign_ : The vertical alignment of an element's label
* **labelHalign** : halign : The horizontal alignment of an element's label
* **labelText** : _string_ : The text to show for an element's label
* **labelFillColor** : _color_ : The fill colour of a label
* **labelOutlineColor** : _color_ : The colour of a label's outline
* **labelOutlineWidth** : _number_ : The thickness of a label's outline (starts outside the boundary of the text)
* **labelFontSize** : _fontsize_ : The font size of labels
* **labelFontStyle** : _fontstyle_ : The font style of labels
* **labelFontDecoration** : _fontdecoration_ : The font decoration of labels
* **labelFontVariant** : _fontvariant_ : The font variant of labels
* **labelFontFamily** : _fontfamily_ : The font family of labels (i.e the font name)
* **labelFontWeight** : _fontweight_ : The font weight of labels
* **labelOpacity** : _percent_ : The overall opacity of labels
* **labelOutlineOpacity** : _percent_ : The opacity of the outline of labels