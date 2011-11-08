# ele.bind() & col.bind()

> ## ele.bind( eventType, function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the element.
> * **function(eventObject)** The callback function to be executed when the event occurs.
>
> ## col.bind( eventType, function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the collection.
> * **function(eventObject)** The callback function to be executed when the event occurs.

## Details

Note that when binding to a collection with `col.one()`, it is the same as calling `ele.one()` individually on each element in the collection:

```js
cy.nodes().one("click", callback); // this line

cy.nodes().each(function(i, node){ // is the same as this block
  node.one("click", callback);
});
```

If you want to have a callback function execute once per a collection, use [`col.once()`](Collection-once).

## Examples

Bind to mouse clicks.
```js
cy.nodes().bind("click", function(event){
  var id = this.data("id"); // `this` holds the 
  console.log( "Clicked node %s", id );
});
```