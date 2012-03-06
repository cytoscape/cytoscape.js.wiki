# ele.json()
Get the element as a [plain JavaScript object](ElementObject).

> ## ele.json()
> Gets the element as [a plain object](ElementObject)

## Details

It is important to note that this function does not stringify the JavaScript object for you.  You can do that yourself with `JSON.stringify`.

## Examples

Get node `n1` as a plain object:
```js
var json = cy.nodes("#n1").json();
var jsonStr = JSON.stringify( json );
```