# ele.bind() & col.bind()

Execute a function whenever an event occurs 

 * on the specified element (as per `ele.bind()`) or 
 * on any element in the specified collection of elements (as per `col.bind()`).

> ## ele.bind( eventType, function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the element.
> * **function(eventObject)** The callback function to be executed when the event occurs.
>
> ## col.bind( eventType, function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the collection.
> * **function(eventObject)** The callback function to be executed when the event occurs.

## Details

You can use the functions named after their corresponding events as a shortcut to [ele.bind()](Element-bind), as follows:

* [ele.select()](Element-select) : when the element is selected
* [ele.unselect()](Element-unselect) : when the element is unselected
* [ele.position()](Element-position) : when the element position is changed
* [ele.data()](Element-data) : when the element data is changed
* [ele.bypass()](Element-bypass) : when the element bypass is changed
* [ele.lock()](Element-lock) : when the element is locked
* [ele.unlock()](Element-unlock) : when the element is unlocked
* TODO more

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