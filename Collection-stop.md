# eles.stop()
Stop any currently running animations on all elements in the collection.

> ## eles.stop()
> Stops all running animations on all elements in the collection

## Details

This function stops currently running animations on the elements in the collection, much like [jQuery.stop()](http://api.jquery.com/stop/).  In the same way, the next animation in an element's queue will be consumed and made currently animating when calling `eles.stop()`.

Callback functions specified with `eles.animate()` and the like are not called when using this function.

## Examples

```js
cy.nodes().animate({
  bypass: { fillColor: "red" }
}, {
  duration: 1000
});

// stop animating n1 after 100 ms
setTimeout(function(){
  cy.nodes("#n1").stop();
}, 100);
```