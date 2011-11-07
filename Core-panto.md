# cy.panTo()

Pans the graph to a specified rendered [position](Position).

> ## cy.panTo( position )
> * **position** : The rendered [position](Position) to pan the graph to.

## Details

This function pans the graph viewport origin to the specified rendered pixel [position](Position).

## Examples

Pan the graph to (100, 100) rendered pixels.
```js
cy.panTo({
  x: 100, // note these fields work with the SVG renderer
  y: 100  // but an alternate renderer may use different coordinates
});
```