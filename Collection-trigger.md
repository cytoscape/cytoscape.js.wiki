# eles.trigger()
Trigger an event on a collection such that bound event handlers are triggered.

> ## eles.trigger( eventType [, extraParameters] )
> **eventType** : An [event type string](EventTypes)
> **extraParameters** : Extra parameters to pass to event handler functions for the event (either a single value or an array of values)
>
> ## eles.trigger( event )
> **event** : A jQuery [event object](http://api.jquery.com/category/events/event-object/) 

## Details

This function triggers the specified event for all elements in the collection, effectively calling all of the event handler functions bound to the elements for the corresponding event.

## Examples

Trigger click with extra parameters:
```js
cy.nodes().bind("click", function(eventObj, param1, param2){
  console.log("Extra params: %s, %s", param1, param2);
}).trigger("click", [ "foo", "bar" ]);
```