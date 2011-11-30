# node.locked()

Get whether the node is locked.

> ## node.locked()
> Gets whether the node is locked

## Details

Returns true if the node is locked, false if the node is unlocked.  For a collection, whether the first element is locked is returned.

## Examples

```js
if( cy.nodes("#n1").locked() ){
  console.log( "n1 is indeed locked" );
} else {
  console.log( "n1 isn't locked, afterall" );
}
```