# ele.visible()

Get whether the element is visible.

> ## ele.visible()

## Details

This function returns true if the renderer determines that the element is visible.  The default SVG renderer determines that an element is visible if in its calculated visual style, `visibility` is `visible`.  The `opacity` visual property does not come into play:  An element with `opacity` set to `0` is still considered visible if `visibility` is `visible`.

## Examples

```js
var isN1Visible = cy.node("n1").visible();
```