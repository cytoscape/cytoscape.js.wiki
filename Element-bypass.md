# ele.bypass()

Override the element's style by setting the bypass, or get the current bypass.

> ## ele.bypass()
> Get the bypass object
> 
> ## ele.bypass( name )
> * **name** : The name of the [visual property](StyleObject) to get
>
> ## ele.bypass( name, value )
> * **name** : The name of the [visual property](StyleObject) to set
> * **value** : The value to set to the visual property
>
> ## ele.bypass( obj )
> * **obj** A key-value object containing a pairs of visual style property names and values to update

## Details

The bypass acts as an override for the visual style of an element.  It's useful for setting temporary styles to elements or for one-off styles that apply to only a very small number of elements.

You can think of the bypass as analogous to the HTML `style` attribute, and `ele.bypass()` as analogous to the jQuery `css()` function.

Using the bypass for showing UI state on elements is not recommended.  In the default SVG renderer, you can assign values to [visual style properties](StyleObject) for selection.  For other states, you can use a pattern similar to CSS styles with visual style mappers and [`ele.data()`](Element-data).

```js

cy.style({
  nodes: {
    color: { 
      defaultValue: "grey",
      customMapper: function(ele){
        if( ele.data("foo") ){
          return "blue";
        } else if( ele.data("bar") ){
          return "red";
        }
      }
    }
  }
  edges: { ... }
});

...

cy.node("n1").data("foo", true); // add 
```

TODO this probably needs changing --- add class functions?