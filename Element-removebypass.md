# ele.removeBypass()

Remove part or all of the bypass.

> ## ele.removeBypass()
> 
> ## ele.removeBypass( key )
> * **key** : The name of the [visual property](StyleObject) to remove
> 
> ## ele.removeBypass( list )
> * **list** : A string of space-separated [visual property](StyleObject) names to remove, or an array of [visual property](StyleObject) names to remove

## Details

If `ele.removeBypass()` is called without arguments, it will remove the entire bypass for the element or collection.

## Examples

```js
var n1 = cy.node("n1");
n1.bypass("fillColor", "red");

// some time later...

n1.removeBypass("fillColor");
```