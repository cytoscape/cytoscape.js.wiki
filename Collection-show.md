# eles.show()

Show the elements.

> ## eles.show()
> Shows all the elements in the collection  

## Details

This function modifies the element's bypass such that the element is visible.

It is important to note that for the default SVG renderer, this modifies the `visibility` visual property to `visible`.  It does not modify the `opacity` property, so the element still may not be able to be seen if `opacity` is set to `0`, for example.

# Examples

```js
cy.nodes().show(); // show all nodes
```