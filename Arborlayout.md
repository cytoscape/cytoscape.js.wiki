# Arbor layout

Positions nodes continuously using the [Arbor](http://arborjs.org/) force-directed algorithm.  The layout finishes when Arbor determines that the system is stable **or** when the specified simulation time has elapsed.

## Coordinate system
2D Cartesian (`x` and `y`)

## Default options
```js
var defaults = {
  ready: undefined,
  liveUpdate: true,
  maxSimulationTime: 8000,
  fit: true,
  padding: [ 50, 50, 50, 50 ],
  ungrabifyWhileSimulating: true,
  repulsion: undefined,
  stiffness: undefined,
  friction: undefined,
  gravity: undefined,
  fps: 30,
  dt: undefined,
  precision: undefined,
  nodeMass: undefined,
  edgeLength: undefined
};
```

## Description of options

**liveUpdate** : A boolean indicating whether to show the graph updating as the layout runs.

**ready** : A callback function that executes when the layout is done.

**maxSimulationTime** : The maximum number of milliseconds to run Arbor until the simulation terminates.  Note that this is a limit on simulation time, and fitting may take additional time.

**fit** : A boolean indicating whether the graph should fit to the viewport when the simulation finishes.

**padding** : An array of four numbers indicating the padding to use when fitting the graph using Arbor's fitting algorithm.  The numbers are ordered in CSS short form order (i.e. `[ top, right, bottom, left ]`).

**ungrabifyWhileSimulating** : A boolean indicating whether grabbing nodes shall be disabled while the simulation is running.  It is recommended you have this option enabled so that the simulation finishes quicker &mdash; the user moving nodes about may complicate and delay the simulation finishing.  

> The following options are well set by Arbor.  You probably won't want to change these, apart in cases where you want to set a function for `nodeMass` or `edgeLength`.

**repulsion** : The force repelling nodes from each other.  The default Arbor value is used when unspecified.

**stiffness** : The rigidity of the edges.  The default Arbor value is used when unspecified.

**friction** : The amount of damping in the system.  The default Arbor value is used when unspecified.

**gravity** : A boolean indicating whether to add additional force attracting nodes to the origin.  The default Arbor value is used when unspecified.

**fps** : The number of times per second the simulation executes a step.  The default Arbor value is used when unspecified.

**dt** : Timestep to use for stepping the simulation.  The default Arbor value is used when unspecified.

**precision** : Accuracy vs. speed in force calculations (zero is fast but jittery, one is smooth but cpu-intensive).  The default Arbor value is used when unspecified.

**nodeMass** : A number or a function returning the mass used in the simulation for a given node.  The default Arbor value is used when unspecified.  For example:

```js
// as a number
var options = {
  nodeMass: 1
  // other options etc...
};

// as a function
var options = {
  nodeMass: function(data){
    return data.weight; // use the weight attribute in the node's data as mass
  }
  // other options etc...
};
```

**edgeLength** : A number or a function returning the length used in the simulation for a given edge.  The default Arbor value is used when unspecified.  For example:

```js
// as a number
var options = {
  edgeLength: 10
  // other options etc...
};

// as a function
var options = {
  edgeLength: function(data){
    return data.weight; // use the weight attribute in the edge data as length
  }
  // other options etc...
};
```