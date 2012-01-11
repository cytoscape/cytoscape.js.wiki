# Selectors

## Details

A selector functions similar to a [jQuery selector](http://api.jquery.com/category/selectors/) on DOM elements, but selectors in Cytoscape Web instead work on [graph elements](Collection).

The selectors can be combined together to make powerful queries in Cytoscape Web, for example:

```js
// get all selected nodes with weight greater than or equal to 30
cy.elements("node[weight >= 30]:selected"); 
```

Selectors can be joined together (effectively creating a logical OR) with commas:

```js
// get both locked nodes AND selected edges 
cy.elements("node:locked, edge:selected");
```

It is important to note that strings need to be enclosed by quotation marks:

```js
cy.filter("node[foo = bar]");   // this doesn't work
cy.filter("node[foo = 'bar']"); // but this does
```

## Selectors

### Group selector (_node_ or _edge_)
Matches elements based on group (`node` for nodes, `edge` for edges).

### _.className_
Matches elements that have the specified class (e.g. use `.foo` for a class named "foo").

### _[name]_
Matches elements if they have the specified data attribute defined (e.g. `[foo]` for an attribute named "foo").

### _[name = value]_
Matches elements if their data attribute matches a specified value (e.g. `[foo = 'bar']` or `[num = 2]`).

### _[name != value]_
Matches elements if their data attribute doesn't match a specified value (e.g. `[foo != 'bar']` or `[num != 2]`).

### _[name > value]_
Matches elements if their data attribute is greater than a specified value (e.g. `[foo > 'bar']` or `[num > 2]`).

### _[name >= value]_
Matches elements if their data attribute is greater than or equal to a specified value (e.g. `[foo >= 'bar']` or `[num >= 2]`).

### _[name < value]_
Matches elements if their data attribute is less than a specified value (e.g. `[foo < 'bar']` or `[num < 2]`).

### _[name <= value]_
Matches elements if their data attribute is less than or equal to a specified value (e.g. `[foo <= 'bar']` or `[num <= 2]`).

### _[name @= value]_
Matches elements if their data attribute contains the specified value ignoring case (e.g. `[foo @= 'bar']`).

### _[name *= value]_
Matches elements if their data attribute contains the specified value as a substring (e.g. `[foo *= 'bar']`).

### _[name @*= value]_
Matches elements if their data attribute contains the specified value as a substring ignoring case (e.g. `[foo @*= 'bar']`).

### _[name ^= value]_
Matches elements if their data attribute starts with the specified value (e.g. `[foo ^= 'bar']`).

### _[name @^= value]_
Matches elements if their data attribute starts with the specified value ignoring case (e.g. `[foo @^= 'bar']`).

### _[name $= value]_
Matches elements if their data attribute ends with the specified value (e.g. `[foo $= 'bar']`).

### _[name @$= value]_
Matches elements if their data attribute ends with the specified value ignoring case (e.g. `[foo @$= 'bar']`).

### _:selected_ selector
Matches selected elements.

### _:unselected_ selector
Matches elements that aren't selected.

### _:locked_ selector
Matches [locked](Element-lock) elements.

### _:unlocked_ selector
Matches elements that aren't [locked](Collection-lock).

### _:visible_ selector
Matches elements that haven't been [hidden](Collection-hide).

### _:hidden_ selector
Matches elements that have been [hidden](Collection-hide).

### _:grabbed_ selector
Matches elements that are being grabbed by the user.

### _:free_ selector
Matches elements that are not currently being grabbed by the user.

### _:grabbable_ selector
Matches elements that are [grabbable](Collection-grabbable) by the user.

### _:ungrabbable_ selector
Matches elements that are not [grabbable](Collection-grabbable) by the user.

### _:removed_ selector
Matches elements that have been [removed](Collection-remove) from the graph.

### _:inside_ selector
Matches elements that have are in the graph (they are not removed).