# cy.one() & cy.background().one()

Add a callback function to be called one time when an event first occurs anywhere on the graph.

> ## cy.one( events [, data], function(eventObject) )
> **events** : A space-separated list of events to bind to; the callback function is run the first time each event occurs  
> **data** : Data to pass to `eventObject.data` for the callback function  
> **function(eventObject)** : The callback function to execute when the event occurs
> 
> ## cy.background().one( events [, data], function(eventObject) )
> **events** : A space-separated list of events to bind to; the callback function is run the first time each event occurs on the background  
> **data** : Data to pass to `eventObject.data` for the callback function    
> **function(eventObject)** : The callback function to execute when the event occurs on the background

## Details

It is important to note that this function executes the specified callback function only the first time the event occurs after binding.  Thus, `cy.one()` is useful for one-off events.

## Examples

```js
cy.one("click", function(){
  console.log("cytoweb clicked");
});

cy.background().one("click", function(){
  console.log("cytoweb bg clicked");
});
```