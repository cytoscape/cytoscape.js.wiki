# cy.layout()

Apply a layout to the graph.

> ## cy.layout( layoutOptions )
> * **layoutOptions** : A [layout options object](LayoutOptions), required fields depend on the layout specified in `layoutOptions.name`

## Examples

Call the random layout:

```js
cy.layout({
  name: "random"
});
```

