# eles.stop()
Stop any currently running animations on all elements in the collection.

> ## eles.stop()
> Stops all running animations on all elements in the collection but doesn't touch the animation queue
>
> ## eles.stop( clearQueue, jumpToEnd )
> Stops all running animations, clearing the animation queue and jumping to the end of the currently running animation as so specified  
>
> **clearQueue** : Whether to clear the animation queue when stopping  
> **jumpToEnd** : Whether to set the properties of the elements to the values corresponding to if the stopped animation were to finish

## Details

This function stops currently running animations on the elements in the collection, much like [jQuery.stop()](http://api.jquery.com/stop/).  In the same way, the next animation in an element's queue will be consumed and made currently animating when calling `eles.stop()`.

Callback functions specified with `eles.animate()` and the like are not called when using this function.

## Examples

```js
cy.nodes().animate({ // animate to red for 1 second
  bypass: { fillColor: "red" }
}, {
  duration: 1000
}).animate({ // then animate to blue for 1 second
  bypass: { fillColor: "blue" }
}, {
  duration: 1000
});

// stop animating some elements after 500 ms
setTimeout(function(){

  cy.nodes().eq(0).stop(); // stop animate to red, and continue to blue
  cy.nodes().eq(1).stop( true ); // stop animate to red, and don't animate to blue either
  cy.nodes().eq(2).stop( true, true ); // jump to end of animate to red, and don't animate to blue

}, 500);
```