# ele.bind() & col.bind()

Execute a function whenever an event occurs 

 * on the specified element (as per `ele.bind()`) or 
 * on any element in the specified collection of elements (as per `col.bind()`).

> ## ele.bind( eventType [, eventData], function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the element.
> * **eventData** A map of extra data to put in `eventObject.data`
> * **function(eventObject)** The callback function to be executed when the event occurs.
>
> ## col.bind( eventType [, eventData], function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the collection.
> * **eventData** A map of extra data to put in `eventObject.data`
> * **function(eventObject)** The callback function to be executed when the event occurs.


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
cy.node("n0").bind("click", function(){
  this.bypass("fillColor", "red");
});
```