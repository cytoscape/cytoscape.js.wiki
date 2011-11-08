# ele.bind()

> ## ele.bind( eventType, function(eventObject) )
> * **eventType** The name of the event to bind to.
> * **function(eventObject)** The callback function to be executed when the event occurs.
>
> ## ele.one( eventType, function(eventObject) )
> * **eventType** The name of the event to bind to.
> * **function(eventObject)** The callback function to be executed only on the first time the event occurs after binding with ele.one().

## Details


## Examples

Bind to mouse clicks.
```js
cy.nodes().bind("click", function(event){
  var id = this.data("id"); // `this` holds the 
  console.log( "Clicked node %s", id );
});
```

## Binding aliases

You can use the functions named after their corresponding events as a shortcut to [ele.bind()](Element-bind), as follows:

* [ele.select()](Element-select) : when the element is selected
* [ele.unselect()](Element-unselect) : when the element is unselected
* [ele.position()](Element-position) : when the element position is changed
* [ele.data()](Element-data) : when the element data is changed
* [ele.bypass()](Element-bypass) : when the element bypass is changed
* [ele.lock()](Element-lock) : when the element is locked
* [ele.unlock()](Element-unlock) : when the element is unlocked