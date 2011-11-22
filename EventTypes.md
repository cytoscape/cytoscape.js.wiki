# Event types

There are a number of event types that you can bind to with Cytoscape Web.  They are listed below.

## User input device events

These are normal browser events that you can bind to via Cytoscape Web.  You can bind these events to the [core](Core), to the [background](Events) of the graph, to [elements](Element), or to [collections of elements](Collection).

 * **mousedown** : when the mouse button is pressed
 * **mouseup** : when the mouse button is released
 * **click** : after mousedown then mouseup
 * **mouseover** : when the cursor is put on top of the target
 * **mouseout** : when the cursor is moved off of the target
 * **mousemove** : when the cursor is moved somewhere on top of the target
 * **touchstart** : when one or more fingers starts to touch the screen
 * **touchmove** : when one or more fingers are moved on the screen
 * **touchend** : when one or more fingers are removed from the screen

## Graph events

These events are custom to Cytoscape Web.  You can bind to these events for [elements](Element) and [collections of elements](Collection).

 * **select** : when an element is selected
 * **unselect** : when an element is unselected
 * **lock** : when an element is locked
 * **unlock** : when an element is unlocked
 * **grab** : when an element is grabbed by the mouse cursor or a finger on a touch input
 * **free** : when an element is freed (i.e. goes from `ele.grabbed() == true` to `ele.grabbed() == false`)
 * **position** : when an element changes position
 * **data** : when an element's data is changed
 * **bypass** : when an element's bypass is changed
 * **add** : when an element is added to the graph
 * **remove** : when an element is removed from the graph