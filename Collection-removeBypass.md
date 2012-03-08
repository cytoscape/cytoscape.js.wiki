# eles.removeBypass()

Remove part or all of the bypass.

> ## eles.removeBypass()
> Removes all of the bypass for all elements in the collection
> 
> ## eles.removeBypass( key )
> Removes a particular visual style property in the bypass for all nodes in the collection  
>
> **key** : The name of the [visual property](StyleObject) to remove
> 
> ## eles.removeBypass( list )
> Removes all specified visual style property in the bypass for all nodes in the collection  
>
> **list** : A string of space-separated [visual property](StyleObject) names to remove, or an array of [visual property](StyleObject) names to remove

## Details

If `eles.removeBypass()` is called without arguments, it will remove the entire bypass for the element or collection.

## Examples

```js
var n1 = cy.nodes("#n1");
n1.bypass("fillColor", "red");

// some time later...

n1.removeBypass("fillColor");
```