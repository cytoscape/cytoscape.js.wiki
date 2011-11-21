# Element object

The element object is used when specifying objects for creation, as in [`cy.add()`](Core-add).  It is simply the fields of an element, specified as a plain object:

```js
cy.add({
  data: { ... },
  position: { ... },
  group: "node", // or "edge"
  bypass: { ... },
  selected: false, // or true
  locked: false // or true
});
```

Only the `group` field is mandatory, though it is strongly recommended to specify an initial position for nodes.  Without an initial position specified, it is up to the renderer to position the node in an arbitrary place.