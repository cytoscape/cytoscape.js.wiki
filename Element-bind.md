# ele.bind(), ele.one(), 

> ## ele.bind( eventType, function(eventObject) )
> * **eventType** The name of the event to bind to.
> * **function(eventObject)** The callback function to be executed when the event occurs.
>
> ## ele.one( eventType, function(eventObject) )
> * **eventType** The name of the event to bind to.
> * **function(eventObject)** The callback function to be executed only on the first time the event occurs after binding with ele.one().
>
> ## col.bind( eventType, function(eventObject) )
> * **eventType** The name of the event to bind to.
> * **function(eventObject)** The callback function to be executed when the event occurs.
>
> ## col.one( eventType, function(eventObject) )
> * **eventType** The name of the event to bind to.
> * **function(eventObject)** The callback function to be executed only on the first time the event occurs after binding with ele.one().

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