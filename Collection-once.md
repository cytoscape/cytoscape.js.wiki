# eles.once()
Add a callback function to be called one time when an event first occurs for any element in the collection.

> ## eles.once( eventType, function(eventObject) )
> Triggers a callback function to be called the first time the specified event occurs for any element in the collection
>
> **eventType** A list of [event types](EventType) to bind to the elements.  
> **function(eventObject)** The callback function to be executed the first time each event occurs for any element in the collection after binding.

## Details

This function triggers a specified callback function the first time each specified event occurs on any element in the collection.

If you want to have a callback function execute once per a element, use [`eles.one()`](Collection-one).

## Examples

Print a message the first time a node is clicked after binding:

```js
cy.nodes().once("click", function(){
  console.log("1st time a node is clicked");
});
```

Print a message on the first node click, and print a message on the first node mouseover.

```js
cy.nodes().once("click mouseover", function(e){
  console.log("1st %s", e.type);
});
```