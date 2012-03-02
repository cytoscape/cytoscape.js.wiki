# eles.restore()

Put the removed elements in the collection back in the graph.

> ## eles.restore()
> Puts the removed elements in `eles` back in the graph

## Details

This function puts elements back in the graph after they have been removed.  It will fail for elements already in the graph.

Elements for which `ele.data("id")` collides with that of an element in the graph will not be added.

```js
var n1 = cy.nodes("#n1");
n1.remove();

// add another node to the graph with id `n1`
cy.add({
  group: "nodes",
  data: { id: "n1" }
});

n1.restore(); // fails since there is another node with id `n1`
```

## Examples

```js
var col = cy.nodes("[weight > 50]").remove();

// do some stuff in between, maybe

col.restore();
```