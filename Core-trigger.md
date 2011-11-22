# cy.trigger()

> ## cy.trigger( events [, extraParameters] )
>  * **events** : A list of space-separated [event names](EventTypes)
>  * **extraParameters** : An array of extra parameters passed to the handler function
> 
> ## cy.trigger( event )
>  * **event** : A jQuery [event object](http://api.jquery.com/category/events/event-object/)
>
> ## cy.background().trigger( events [, extraParameters] )
>  * **events** : A list of space-separated [event names](EventTypes) to bind directly to the graph background
>  * **extraParameters** : An array of extra parameters passed to the handler function
> 
> ## cy.background().trigger( event )
>  * **event** : A jQuery [event object](http://api.jquery.com/category/events/event-object/) to bind directly to the graph background

## Examples

```js
cy.bind("click", function(){
  console.log("click");
});

cy.trigger("click"); // prints "click"
```

