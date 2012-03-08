# eles.scratch()
Read or write per-element data used to store things like extension state.

> ## ele.scratch( name )
> Gets the scratchpad value with the specified name  
>
> **name** : The name of scratchpad value to get
>
> ## eles.scratch( name, value )
> Sets the scratchpad value with the specified name to the specified value for all elements in the collection
>   
> **name** : The name of the scratchpad value to set  
> **value** : The value of the scratchpad value to set

## Details

This function allows you to easily store data on a per-element basis without tampering with the element's [data](Collection-data).  You should namespace your data with the name of your extension, such as `foo`, so that your scratchpad data doesn't collide with that of other extension writers.

## Examples

Store an object in the scratchpad for a node for extension `foo`.
```js
node.scratch("foo", {});
```

If you've set an object as the value in the scratchpad for your extension, you can set fields in the object like this:
```js
node.scratch("foo").bar = "hello"; // this
node.scratch("foo.bar", "hello");  // is the same as this
```

You can get values in a similar fashion:
```js
var hello1 = node.scratch("foo").bar; // this 
var hello2 = node.scratch("foo.bar"); // is the same as this
```