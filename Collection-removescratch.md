# eles.removeScratch()
Remove per-element data used to store things like extension state.

> ## eles.removeScratch()
> Removes all scratchpad data for all elements in the collection
> 
> ## eles.removeScratch( name )
> Removes the scratchpad data for the specified name for all elements in the collection  
>
> **name** : The name of the scratchpad data (e.g. extension name) to delete

## Details

This function removes scratchpad data for all elements in the collection.  This function is useful for cleanup when your extension is being reinitialised, destroyed, et cetera.

## Examples

Remove all scratchpad data for all elements:
```js
cy.elements().removeScratch();
```

Remove scratchpad data for the extension named `foo` for all elements
```js
cy.elements().removeScratch("foo");
```