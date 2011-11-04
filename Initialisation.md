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