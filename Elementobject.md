# Element object

The element object is used when specifying objects for creation, as in [`cy.add()`](Core-add).  It is simply the fields of an element, specified as a plain object:

```js
cy.add({
  data: { ... },
  position: { ... },
  group: "node", // or "edge"
  bypass: { ... },
  selected: false, // or true
  locked: false, // or true
  grabbable: true, // or false
});
```

For nodes, only the `group` field is mandatory, though it is strongly recommended to specify an initial position.  Without an initial position specified, it is up to the renderer to position the node in an arbitrary place.

For edges, it is also necessary to specify `data.target` and `data.source`, since the source and target of an edge define it.

The `data.id` field is implicitly required.  When elided, the `data.id` field will be given an arbitrary unique ID string.