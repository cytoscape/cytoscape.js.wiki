# cy.add()
Add elements to the graph.

> ## cy.add( elementsAsPlainObj )
> * **elementsAsPlainObj** : An array of elements specified by plain objects.
> 
> ## cy.add( elementAsPlainObj )
> * **elementAsPlainObj** : A single element specified by a plain object.
> 
> ## cy.add( collection )
> * **collection** : A [collection](Collection) of elements.
> 
> ## cy.add( element )
> * **element** : An [element](Element).

If plain element objects are used, then [a specific format for the objects](ElementObject) must be followed.

## Examples

Add an element with a position

```js
cy.add([
  { group: "nodes", data: { id: "n0" }, position: { x: 100, y: 100 } },
  { group: "nodes", data: { id: "n1" }, position: { x: 200, y: 200 } },
  { group: "edges", data: { id: "e0", source: "n0", target: "n1" } }
]);
