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

### global
Contains global visual styles, such as the selection colour.  The list of properties available to set in 

* **panCursor** : The cursor used when panning
* **selectionFillColor** : The fill colour of the selection rectangle
* **selectionOpacity** : The fill opacity of the selection rectangle
* **selectionBorderColor** : The border colour of the selection rectangle
* **selectionBorderWidth** : The thickness of the border of the selection rectangle

### selectors
Contains a map of [selectors](Selector).  Each selector maps to an object describing the visual style corresponding to that selector.  The list of 
