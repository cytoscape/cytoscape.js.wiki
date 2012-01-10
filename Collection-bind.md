# eles.bind()

Execute a function whenever an event occurs on one of the elements in the collection.

> ## eles.bind( eventType [, eventData], function(eventObject) )
> **eventType** A space-separated list of [event types](EventType) to bind to the elements  
> **eventData** A map of extra data to put in `eventObject.data`  
> **function(eventObject)** The callback function to be executed when the event occurs


## Examples

Bind to mouse clicks:
```js
cy.nodes().bind("click", function(event){
  var id = this.data("id"); // `this` holds the reference to the element that triggered the event
  console.log( "Clicked node %s", id );
});
```

Change the color of node `n0` to red on click:
```js
cy.nodes("#n0").bind("click", function(){
  this.bypass("fillColor", "red");
});
```