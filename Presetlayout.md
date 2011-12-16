# Preset layout

Positions nodes based on specified [position objects](PositionObject).

## Coordinate system
This layout has no set coordinate system.  You specify position objects yourself, and so, this layout works independently of any fixed coordinate system.

## Default options
```js
var defaults = {
  name: "preset",
  ready: undefined,
  fit: true,
  positions: undefined
};
```

## Description of options

**ready** : A callback function that executes when the layout is done.

**fit** : A boolean indicating whether to adjust the zoom and pan of the graph to fit the graph to the viewport.

**positions** : A key-value map of node ID strings to position objects.  For example:

```js
var options = {
  positions: {
    "n0": { x: 0, y: 100 },
    "n1": { x: 100, y: 100 },
    "n2": { x: 0, y: 200 },
    "n3": { x: 100, y: 200 }
  }
  // and so on...
};
```