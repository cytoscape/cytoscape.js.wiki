# cy.zoom()

> ## cy.zoom( level ) : Set the current zoom level
> * **level** : The zoom level to zoom to.
>
> ## cy.zoom() : Get the current zoom level

## Details

The zoom level must be a positive number.  Zoom levels that are not numbers are ignored; zoom levels that are numbers but outside of the range of valid zoom levels are considered to be the closest, valid zoom level.

## Examples

Zoom in to factor 2
```js
cy.zoom(2);
```

Zoom in to the minimum zoom factor
```js
cy.zoom(0); // 0 is outside of the valid range and
            // its closest valid level is the min
```

Zoom in to the maximum zoom factor
```js
cy.zoom(1/0); // infinity is outside of the valid range and
              // its closest valid level is the max
```