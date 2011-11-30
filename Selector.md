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

## [Group selector ("node" or "edge")](Selector-group)
Matches elements based on whether they are nodes or edges.

## [Data attribute exists selector [name]](Selector-attributeExists)
Matches elements based on whether they have the specified data attribute defined.

## [Data attribute equals selector [name = "value"]](Selector-attributeEquals)
Matches elements based on whether their data attribute matches a specified value.

## [Data attribute not equals selector [name != "value"]](Selector-attributeNotEquals)
Matches elements based on whether their data attribute doesn't match a specified value.

## [Data attribute numeric comparison selector (e.g. [name > 1], [name <= 2])](Selector-attributeGreaterThan)
Matches elements based on whether their data attribute compares true with the specified operator.

## [:selected selector](Selector-selected)
Matches selected elements.

## [:unselected selector](Selector-unselected)
Matches elements that aren't selected.

## [:locked selector](Selector-locked)
Matches [locked](Element-lock) elements.

## [:unlocked selector](Selector-unlocked)
Matches elements that aren't [locked](Element-lock).

## [:visible selector](Selector-visible)
Matches elements that haven't been [hidden](Element-hide).

## [:hidden selector](Selector-hidden)
Matches elements that have been [hidden](Element-hide).

## [:grabbed selector](Selector-grabbed)
Matches elements that are being grabbed by the user.

## [:free selector](Selector-free)
Matches elements that are not currently being grabbed by the user.

## [:grabbable selector](Selector-grabbable)
Matches elements that are grabbable by the user, i.e. `ele.grabbable() == true`.

## [:ungrabbable selector](Selector-ungrabbable)
Matches elements that are not grabbable by the user, i.e. `ele.grabbable() == false`.

## [:removed selector](Selector-removed)
Matches elements that have been [removed](Element-remove) from the graph.

## [:inside selector](Selector-inside)
Matches elements that have are in the graph (they are not removed).