# Core events

These are event functions on the [core API](Core).  There are also event functions for [elements](ElementEvents) and [collections](CollectionEvents).

You can bind to a number of [event types](EventTypes).

## [cy.bind()](Core-bind)
Bind to an event that happens anywhere in the graph.

## [cy.unbind()](Core-unbind)
Remove a previous binding to an event that happens anywhere in the graph.

## [cy.one()](Core-one)
Add a callback function to be called one time when an event first occurs anywhere on the graph.

## [cy.trigger()](Core-trigger)
Trigger an event on the graph.

## [cy.background().bind()](Core-bind)
Bind to an event that happens specifically on the background of the graph.

## [cy.background().unbind()](Core-unbind)
Remove a previous binding to an event that happens specifically on the background of the graph.

## [cy.background().one()](Core-one)
Add a callback function to be called one time when an event first occurs on the background of the graph.

## [cy.background().trigger()](Core-trigger)
Trigger an event that happens specifically on the background of the graph.