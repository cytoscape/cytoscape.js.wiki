# eles.unbind()

Remove a callback function bound by `eles.bind()`, `eles.one()`, or `eles.once()`.

> ## eles.unbind( eventType )
> **eventType** : A space-separated list of event types for which all handlers will be unbound
> 
> ## eles.unbind( eventType, handler )
> **eventType** : A space-separated list of event types for which `handler` will be unbound  
> **handler** : A callback function to unbind

## Details

When called without the `handler` argument, `ele.unbind()` removes all handlers bound to the element for the specified event types.

## Examples

```js
cy.nodes().unbind("click"); // remove all click handlers for all nodes
```