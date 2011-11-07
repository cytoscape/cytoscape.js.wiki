You can initialise Cytoscape Web in one of two ways.  There is a jQuery style and an object style.  The choice of style is a matter of preference, since neither one will limit what you can do with it.

## jQuery style

You can initialise Cytoscape Web on a HTML element using the traditional jQuery style: 

```js
$("#cy").cytoscapeweb({ // for some div with id 'cy'
  ready: function(cy){
    // you can access the core object API through cy
  },
  ...
});
```

This initialises Cytoscape Web and returns back to you your instance of jQuery.  You can continue using jQuery functions, as usual for a jQuery plugin.

For example, 

```js
$("#cy").cytoscapeweb(options).css("background", "red");
```

Because this style doesn't give you access to the `cy` object outside of the callback function, there is an option to get the `cy` object from a jQuery selector.

```js
$("#cy").cytoscapeweb(options);
var cy = $("#cy").cytoscapeweb("get"); // now we have a global reference to `cy`
```

Alternatively, you can call functions on the Cytoscape Web object associated with a particular HTML element by using the jQuery function call pettern:

```js
// pattern: $("#cy").cytoscapeweb(functionName, param1, param2, param3, ...)
$("#cy").cytoscapeweb("elements", "[weight>20]");
cy.elements("[weight>20]"); // functionally the same as the above line
```



## Object style

You can initialise Cytoscape Web on a HTML element using a jQuery selector.
```js
var cy = $.cytoscapeweb({
  selector: "#cy",
  ready: function(cy){
    // you can access the core object API through cy in the callback here
  },
  ...
}); // or you can access the core object API through cy stored in the return value
```

Then you can access API functions through the object, `cy`, returned by the plugin initialisation function.




## The ready callback

All of your code that uses the core object API, i.e. through the `cy` object in the examples above, must do so after the `ready` callback function has executed.  You can specify the `ready` callback in the initialisation options, outlined below.




## Initialisation options

An instance of Cytoscape Web has a number of options that can be set on initialisation.  They are outlined below.

```js
$("#cy").cytoscapeweb({
  layout: { ... },
  renderer: { ... },
  style: { ... },
  ready: function(cy){ ... },
  elements: {
    nodes: [ ... ],
    edges: [ ... ]
  }
});

$.cytoscapeweb({
  selector: "#cy", // you use selector only with the object style
  ...
});
```

 * **layout** : A [layout options object](LayoutOptions).  By default, the [grid layout](GridLayoutOptions) is used with default options.

 * **renderer** : A [renderer options object](RendererOptions).  By default, the [SVG renderer](SvgRendererOptions) is used with default options.

 * **style** : A [visual style object](VisualStyleOptions).  The default style of the renderer specified in `renderer` is used by default.

 * **ready** : A callback function that is called when Cytoscape Web is ready to be interacted with.  You can not call functions on the `cy` object before this function executes.
  * **cy** : `object` : The [core Cytoscape Web object](Core), through which you access the API.

 * **elements.nodes** & **elements.edges** : An array of [raw elements data object](ElementsDataObject) that specifies details about a particular node or edge in your graph.

## Short alias

Cytoscape Web can also be called using a shorter alias, `cy`, for convenience.

For example:

```js
$("#cy").cy(options); // this line is functionally the same as the longer line below
$("#cy").cytoscapeweb(options);

var cy = $("#cy").cy("get"); // these lines are also the same
var cy = $("#cy").cytoscapeweb("get");

$("#cy").cy("nodes", ":selected"); // these lines are also all the same
$("#cy").cytoscapeweb("nodes", ":selected");
$("#cy").cy("get").nodes(":selected");
$("#cy").cytoscapeweb("get").nodes(":selected");
```

It is important to note that if `jQuery.cy` or `jQuery.fn.cy` has already been defined, then Cytoscape Web will not allow the use of the short `cy` alias to avoid naming collisions.