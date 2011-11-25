# node.locked()

Get whether a node is locked.

> ## node.locked()

## Details

Returns true if the node is locked, false if the node is unlocked.

## Examples

```js
if( cy.node("n1").locked() ){
  console.log( "n1 is indeed locked" );
}
```