# Selectors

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

## Group selector ("node" or "edge")
Matches elements based on whether they are nodes or edges.

## Data attribute exists selector [name]
Matches elements based on whether they have the specified data attribute defined.

## Data attribute equals selector [name = 1]
Matches elements based on whether their data attribute matches a specified value.

## Data attribute not equals selector [name != 1]
Matches elements based on whether their data attribute doesn't match a specified value.

## Data attribute greater than selector [name > 1]
Matches elements based on whether their data attribute is greater than a specified value.

## Data attribute greater than or equal to selector [name >= 1]
Matches elements based on whether their data attribute is greater than or equal to a specified value.

## Data attribute less than selector [name < 1]
Matches elements based on whether their data attribute is less than a specified value.

## Data attribute less than or equal to selector [name <= 1]
Matches elements based on whether their data attribute is less than or equal to a specified value.

## :selected selector
Matches selected elements.

## :unselected selector
Matches elements that aren't selected.

## :locked selector
Matches [locked](Element-lock) elements.

## :unlocked selector
Matches elements that aren't [locked](Collection-lock).

## :visible selector
Matches elements that haven't been [hidden](Collection-hide).

## :hidden selector
Matches elements that have been [hidden](Collection-hide).

## :grabbed selector
Matches elements that are being grabbed by the user.

## :free selector
Matches elements that are not currently being grabbed by the user.

## :grabbable selector
Matches elements that are grabbable by the user, i.e. `ele.grabbable() == true`.

## :ungrabbable selector
Matches elements that are not grabbable by the user, i.e. `ele.grabbable() == false`.

## :removed selector
Matches elements that have been [removed](Collection-remove) from the graph.

## :inside selector
Matches elements that have are in the graph (they are not removed).