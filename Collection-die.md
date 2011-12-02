## eles.die()

Remove a callback function bound via `col.live()`.

> ## eles.die( eventType )
> **eventType** : A space-separated list of event types for which all handlers will be unbound
>
> ## eles.die( eventType, handler )
> **eventType** : A space-separated list of event types for which handler will be unbound
> **handler** : The callback function to unbind

## Details

This function unbinds a callback function previously bound to an event via `eles.live()`.  That is, `eles.die()` is to `eles.live()` as `eles.unbind()` is to `eles.bind()`.

## Examples

```js
cy.nodes().live("click", function(){
  console.log( "just clicked node `%s`", this.data("id") );
});

// some time later...

cy.nodes().die("click"); // remove all click handlers
```