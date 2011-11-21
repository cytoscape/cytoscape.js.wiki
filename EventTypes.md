# Event types

There are a number of event types that you can bind to with Cytoscape Web.  They are listed below.

 * **mousedown** : when the mouse button is pressed
 * **mouseup** : when the mouse button is released
 * **click** : after mousedown then mouseup
 * **mouseover** : when the cursor is put on top of the target
 * **mouseout** : when the cursor is moved off of the target
 * **mousemove** : when the cursor is moved somewhere on top of the target
 * **select** : when an element is selected
 * **unselect** : when an element is unselected
 * **lock** : when an element is locked
 * **unlock** : when an element is unlocked
 * **grab** : when an element is grabbed
 * **free** : when an element is freed (i.e. goes from `ele.grabbed() == true` to `ele.grabbed() == false`)
 * **position** : when an element changes position
 * **data** : when an element's data is changed
 * **bypass** : when an element's bypass is changed'
 * **add** : when an element is added to the graph
 * **remove** : when an element is removed from the graph