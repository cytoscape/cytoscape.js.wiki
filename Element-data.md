# ele.data()

Read and write client-defined data associated with the element or collection.

> ## ele.data()
> 
> ## ele.data( key )
> * **key** : The name of the data field to get
> 
> ## ele.data( key, value )
> * **key** : The name of the data field to set
> * **value** : The value to set to the data field
> 
> ## ele.data( obj )
> * **obj** : The object of key value pairs to update

## Details

When called with no arguments, `ele.data()` returns the entire data object, a key-value pair object with keys corresponding to data field names.

It is important to note that this function updates all elements in a collection with the same key-value pairs specified.  Getting the data for a collection returns an aligned-index array of the data for each element in the collection.

It is also important to note that some data fields are immutable.  You can not change the following data fields:

 * `id` : `id` can not be changed for both nodes and edges
 * `source` : `source` can not be changed for edges
 * `target` : `target` can not be changed for edges

## Examples

Get the whole data object:

```js
var data = cy.node("n1").data();

$.each(data, function(key, value){
  console.log("%s = %o", key, value);
});
```

Get the `id` data attribute:

```js
var id = cy.node("n1").data("id");
console.log("ID should be `n1`: `$s`", id);
```

Set `weight`:

```js
cy.node("n1").data("weight", 56);
```

Set the `foo` and `bar` via an object:

```js
cy.node("n1").data({
  foo: 1,
  bar: 2
});
```