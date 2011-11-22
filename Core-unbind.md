# cy.unbind()

Unbind to an event that happens anywhere in the graph via `cy.unbind()`, or unbind to an event that occurs specifically on the background of the graph with `cy.background().unbind()`.

> ## cy.unbind( events, [handler] )
>  * **events** : A list of space-separated [event names](EventTypes)
>  * **handler** : A reference to the handler function to unbind to
>
> ## cy.background().unbind( events, [handler] )
>  * **events** : A list of space-separated [event names](EventTypes) to unbind to the background
>  * **handler** : A reference to the handler function to unbind to

## Details

`cy.unbind()` works only for handlers bound directly to the core.

This does not work:

```js
cy.nodes().bind("click", handler);

// doesn't unbind handler, since handler was bound to a collection
// of nodes---not the core
cy.unbind("click"); 
```

## Examples

Bind then unbind:

```js
var handler1 = function(){
  console.log("handler 1");
};

var handler2 = function(){
  console.log("handler 2");
};

cy.bind("click", handler1);
cy.bind("click", handler2);

cy.trigger("click"); // handler1 & handler2 triggered

cy.unbind("click", handler1);
cy.trigger("click"); // only handler2 triggered 

cy.unbind("click"); // all click handlers are unbound
cy.trigger("click"); // nothing triggered
```