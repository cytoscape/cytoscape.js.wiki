# eles.die()

Remove a callback function bound via [`eles.live()`](Collection-live).

> ## eles.die( eventType )
> Removes all handler functions for the specified event type for the top-level selector of the collection
>
> **eventType** : A space-separated list of event types for which all handlers will be unbound
>
> ## eles.die( eventType, handler )
> Removes the specified handler function for the specified event type for the top-level selector of the collection
>
> **eventType** : A space-separated list of event types for which handler will be unbound  
> **handler** : The callback function to unbind

## Details

This function unbinds a callback function previously bound to an event via `eles.live()`.  That is, `eles.die()` is to `eles.live()` as `eles.unbind()` is to `eles.bind()`.

The exact same selector used in `eles.live()` must be used in `eles.die()` to successfully unbind the handlers bound via `eles.live()`.  You may consider saving the selector string in a variable for reuse later with `eles.die()`:

```js
var sel = "node[weight > 30]:unselected";
var handler = function(){ /* do something clever */ };

// here we bind
cy.elements(sel).live("click", handler);

// and here we unbind
cy.elements(sel).die("click", handler);
```

It is good practice to follow this pattern.

## Examples

```js
var handler = function(){
  console.log( "just clicked node `%s`", this.data("id") );
};
cy.nodes().live("click", handler);

// some time later...

cy.nodes().die("click", handler); // remove handler
cy.nodes().die("mouseover"); // also remove any mouseover handlers
```