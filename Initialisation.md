You can initialise Cytoscape Web in one of two ways.  There is a jQuery style and an object style.  The choice of style is a matter of preference, since neither one will limit what you can do with it.


## jQuery style

You can initialise Cytoscape Web on a HTML element using the traditional jQuery style: 

```js
$("#cy").cytoscapeweb({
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

 * **layout** : `object` : A [layout options object](LayoutOptions).  By default, the [grid layout](GridLayoutOptions) is used with default options.

 * **renderer** : `object` : A [renderer options object](RendererOptions).  By default, the [SVG renderer](SvgRendererOptions) is used with default options.

 * **style** : `object` : A [visual style object](VisualStyleOptions).  The default style of the renderer specified in `renderer` is used by default.

 * **ready** : `function(cy)` : A callback function that is called when Cytoscape Web is ready to be interacted with.  You can not call functions on the `cy` object before this function executes.
  * **cy** : `object` : The [core Cytoscape Web object](Core), through which you access the API.
