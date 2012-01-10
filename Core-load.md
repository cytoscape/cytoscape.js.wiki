## cy.load()

Load a graph into Cytoscape Web.

> ## cy.load( eleObjs )
> **eleObjs** : The set of elements as [plain objects](ElementObject) to load into Cytoscape Web

## Details

Note that `eleObjs` can be specified as an array with each element specifying its `group`, or alternatively, `eleObjs` can be specified as a `group`-indexed map.

## Examples

As an array:
```js
cy.load([
  { data: { id: "n1" }, group: "nodes" },
  { data: { id: "n2" }, group: "nodes" },
  { data: { id: "e1", source: "n1", target: "n2" }, group: "edges" }
]);
```

As a `group`-indexed map:
```js
cy.load({
  nodes: [
    { data: { id: "n1" } },
    { data: { id: "n2" } }
  ],

  edges: [
    { data: { id: "e1", source: "n1", target: "n2" } }
  ]
});
```