# cy.bind() & cy.background().bind()

Bind to an event that happens anywhere in the graph via `cy.bind()`, or bind to events that occur specifically on the background via `cy.background().bind()`.

> ## cy.bind( events [, data], function(eventObject) )
>  **events** : A list of space-separated [event names](EventTypes)  
>  **data** : Data passed to the callback function in `eventObject.data`  
>  **function(eventObject)** : The callback function to be executed when one of the events occurs
> 
> ## cy.background().bind( events [, data], function(eventObject) )
>  **events** : A list of space-separated [event names](EventTypes) to bind to the background of the graph  
>  **data** : Data passed to the callback function in `eventObject.data`  
>  **function(eventObject)** : The callback function to be executed when one of the events occurs on the background

## Details

It is important to note that `cy.background().bind()` will get events that occur specifically on the background of the visualisation.  Events on nodes **do not** bubble up to the background, for example.

On the other hand, `cy.bind()` **will** get events bubbled up from child elements, such as nodes.  It also gets events that occur on the background.

## Examples

Bind to a click anywhere (e.g. on a node, on an edge, on the background, etc.):

```js
cy.bind("click", function(){
  console.log("clicked on cytoweb");
});
```

Bind to clicks that happen specifically on the background (i.e. clicks on nodes and edges won't trigger this):

```js
cy.background().bind("click", function(){
  console.log("clicked on the bg");
});
```