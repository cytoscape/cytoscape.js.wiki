# Springy layout

Positions nodes continuously using the Springy force-directed algorithm for a given amount of time.

## Coordinate system
2D Cartesian (`x` and `y`)

## Default options
```
var defaults = {
  ready: undefined,
  maxSimulationTime: 1000,
  ungrabifyWhileSimulating: true,
  fit: true
};
```

## Description of options

**ready** : A callback function that executes when the layout is done.

**maxSimulationTime** : The maximum number of milliseconds to run the simulation.

**ungrabifyWhileSimulating** : Whether to disable grabbing nodes while the simulation is being run.

**fit** : Whether to adjust the viewport after the simulation is run so that the graph fits in the viewport.