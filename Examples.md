# Examples

## Make nodes red on click

```js
cy.nodes().live("click", function(event){
  this.bypass("fillColor", "red");
});
```

More examples to come.