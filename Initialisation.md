You can initialise Cytoscape Web in one of two ways.  There is a jQuery style and an object style.

## jQuery style

You can initialise Cytoscape Web on a HTML element using the traditional jQuery style:

`$("#cy").cytoscapeweb(options);`

This initialises Cytoscape Web and returns back to you your instance of jQuery.  You can continue using jQuery functions, as usual for a jQuery plugin.

For example,

`$("#cy").cytoscapeweb(options).css("background", "red");`