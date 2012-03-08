# nodes.positions()

Set the positions for the nodes in the collection dynamically in one call.

> ## nodes.positions( function(index, element) )
> Sets the positions of the nodes via a callback function  
>
> * **function(index, element)** : A function that returns a [position object](PositionObject) for a given node, `element`, at index, `index`, in the collection
> 
> ## nodes.positions( positionObj )
> Sets the positions of the nodes all to the specified position 
>
> * **positionObj** : A [position object](PositionObject) which is used as the position for all elements in the collection

## Details

The analogue of this function for a single node is [`node.position()`](Collection-position).

This function is useful for setting the positions of a set of nodes without having the renderer redraw for each node.  The renderer treats this function as though all nodes in the collection were moved together at once, thereby having the renderer redraw only once.

## Examples

Set with a function:

```js
cy.nodes().positions(function(i, node){
  if( node.selected() ){
    return { x: 100, y: 200 };
  } else {
    return { x: Math.random() * 1000, y: Math.random() * 1000 };
  }
});
```

Set with an object (same as [`node.position()`](Collection-position)):

```js
cy.nodes().positions({ x: 123, y: 456 });
```