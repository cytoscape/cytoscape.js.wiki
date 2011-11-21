# cy.add()
Add elements to the graph.

&gt; ## cy.add( elementsAsPlainObj )
&gt; * **elementsAsPlainObj** : An array of elements specified by [plain objects](ElementObject).
&gt; 
&gt; ## cy.add( elementAsPlainObj )
&gt; * **elementAsPlainObj** : A single element specified by a [plain object](ElementObject).
&gt; 
&gt; ## cy.add( collection )
&gt; * **collection** : A [collection](Collection) of elements.
&gt; 
&gt; ## cy.add( element )
&gt; * **element** : An [element](Element).

## Details

If plain element objects are used, then [a specific format for the objects](ElementObject) must be followed.  It is important to note that the `group` attribute must be specified for plain objects, as this function can not infer whether the elements added are nodes or edges.

## Examples

Add a node from a plain object.

```js
cy.add({ group: &quot;nodes&quot;, data: { id: &quot;n0&quot; } });
```

Add nodes and edges to the graph as plain objects:

```js
cy.add([
  { group: &quot;nodes&quot;, data: { id: &quot;n0&quot; }, position: { x: 100, y: 100 } },
  { group: &quot;nodes&quot;, data: { id: &quot;n1&quot; }, position: { x: 200, y: 200 } },
  { group: &quot;edges&quot;, data: { id: &quot;e0&quot;, source: &quot;n0&quot;, target: &quot;n1&quot; } }
]);
```

Add elements:

```js
var n0 = cy.node(&quot;n1&quot;);
var n1 = cy.node(&quot;n2&quot;);
var e0 = cy.edge(&quot;e0&quot;);
n1.collection().add(n2).add(n3).remove(); // remove n0, n1, and e0

var n1e0 = n1.collection().add(e0);
cy.add(n0); // add a single element, n0
cy.add(n1e0); // add the collection of n1 and e0
```