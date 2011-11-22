# cy.bind()

Bind to an event that happens anywhere in the graph.

> ## cy.bind( events [, data], function(eventObject) )
>  * **events** : A list of space-separated [event names](EventTypes)
>  * **data** : Data passed to the callback function in `eventObject.data`
>  * **function(eventObject)** : The callback function to be executed when one of the events occurs

## Examples

Bind to a click anywhere (e.g. on a node, on an edge, on the background, etc.):

```js
cy.bind("click", function(){
  console.log("clicked on cytoweb");
});
```