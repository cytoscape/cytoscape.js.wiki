# ele.restore()

Puts an element or a collection back in the graph.

> ## ele.restore()

## Details

Elements for which `ele.data("id")` collides with that of an element in the graph will not be added.

```js
var n1 = cy.node("n1");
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