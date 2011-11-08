# ele.bind() & col.bind()

> ## ele.bind( eventType, function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the element.
> * **function(eventObject)** The callback function to be executed when the event occurs.
>
> ## col.bind( eventType, function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the collection.
> * **function(eventObject)** The callback function to be executed when the event occurs.

## Details


## Examples

Bind to mouse clicks.
```js
cy.nodes().bind("click", function(event){
  var id = this.data("id"); // `this` holds the 
  console.log( "Clicked node %s", id );
});
```