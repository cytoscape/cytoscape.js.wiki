# eles.bypass()

Override the style of the elements by setting the bypass, or get the current bypass.

> ## ele.bypass()
> Get the [bypass object](StyleObject) for the element
>
> ## ele.bypass( name )
> Gets the value of the bypass for a particular visual property  
>
> **name** : The name of the [visual property](StyleObject) to get for the element
> 
> ## eles.bypass( name, value )
> Sets the value of the bypass for a particular visual property  
>
> **name** : The name of the [visual property](StyleObject) to set for the elements  
> **value** : The value to set to the visual property for the elements
>
> ## eles.bypass( obj )
> Sets the value of the bypass for multiple visual properties at once  
>
> **obj** : A key-value object containing a pairs of visual style property names and values to update

## Details

It is important to note that the getter versions of this function work only for a single element.

The bypass acts as an override for the visual style of an element.  It's useful for setting temporary styles to elements or for one-off styles that apply to only a very small number of elements.

You can think of the bypass as analogous to the HTML `style` attribute, and `eles.bypass()` as analogous to the jQuery `css()` function.

Using the bypass for showing UI state on elements is not recommended.  In the default SVG renderer, you can assign values to [visual style properties](StyleObject) for arbitrary selectors.  For other states, you can use a pattern similar to CSS styles with visual style mappers and [classes](CollectionStyle).

## Examples

Get the bypass object for `n1`:

```js
var bypass = cy.nodes("#n1").bypass();
```

Get the bypass field `fillColor` for `n1`:

```js
var color = cy.nodes("#n1").bypass("fillColor");
```

Set the colour of some nodes:

```js
cy.nodes(".foo[weight > 50]:selected").bypass("fillColor", "red");
```

Set some visual properties for some nodes:

```js
cy.nodes(".foo[weight > 50]:selected").bypass({
  fillColor: "red",
  borderColor: "black"
});
```