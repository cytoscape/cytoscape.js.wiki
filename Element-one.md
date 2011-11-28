# ele.one()

> ## ele.one( eventType, function(eventObject) )
> * **eventType** The [event type](EventType) to bind to the element.
> * **function(eventObject)** The callback function to be executed only the first time per element when the event occurs after binding.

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

Print a message the first time `n1` is clicked after binding:

```js
cy.node("n1").one("click", function(){
  console.log("1st click of n1");
});
```