# cy.unbind()

Unbind to an event that happens anywhere in the graph.

> ## cy.unbind( events, handler )
>  * **events** : A list of space-separated [event names](EventTypes)
>  * **handler** : A reference to the handler function to unbind to

## Examples

Bind then unbind:

```js
var handler = function(){
  console.log("clicked on cytoweb");
};

cy.bind("click", handler);
cy.trigger("click"); // handler triggered

cy.unbind("click", handler);
cy.trigger("click"); // handler not triggered

```