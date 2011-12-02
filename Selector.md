# Selectors

## Details

A selector functions similar to a [jQuery selector](http://api.jquery.com/category/selectors/) on DOM elements, but selectors in Cytoscape Web instead work on [graph elements](Element).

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

It is important to note that strings of more than one word need to be enclosed by quotation marks, so it's good practice to always enclose strings in quotes.

```js
cy.filter("node[foo = bar]"); // this works for 'bar'
cy.filter("node[foo = 'bar']"); // but this is better
cy.filter("node[foo = bar ]"); // this searches for 'bar' even though there's
                               // an extra space because there are no quotes
cy.filter("node[foo = bar baz]"); // this doesn't work
cy.filter("node[foo = 'bar baz']"); // this works
```

## Selectors

### Group selector (_node_ or _edge_)
Matches elements based on whether they are nodes or edges.

### Data attribute exists selector _[name]_
Matches elements based on whether they have the specified data attribute defined.

### Data attribute equals selector _[name = 1]_
Matches elements based on whether their data attribute matches a specified value.

### Data attribute not equals selector _[name != 1]_
Matches elements based on whether their data attribute doesn't match a specified value.

### Data attribute greater than selector _[name > 1]_
Matches elements based on whether their data attribute is greater than a specified value.

### Data attribute greater than or equal to selector _[name >= 1]_
Matches elements based on whether their data attribute is greater than or equal to a specified value.

### Data attribute less than selector _[name < 1]_
Matches elements based on whether their data attribute is less than a specified value.

### Data attribute less than or equal to selector _[name <= 1]_
Matches elements based on whether their data attribute is less than or equal to a specified value.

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