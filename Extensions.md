# Extensions specification

## Introduction

You can write extensions that add functionality to Cytoscape Web.  This document serves as an overview of how to write a Cytoscape Web extension.

## Types of extensions

There are several types of extensions you can write for Cytoscape Web, outlined below by their respective `name`s.

* [`layout`](Layout) : a layout that positions nodes
* [`renderer`](Renderer) : a renderer that draws the graph
* [`core`](CoreExtensions) : a function added to the [core API](Core)
* [`collection`](CollectionExtensions) : a function added to the [collections API](Collection)

## Naming conventions

A Cytoscape Web extension should be placed in its own file, such as `jquery.cytoscapeweb.type.name.js`, where `type` denotes the extension type and `name` denotes the extension name.  For example, a layout named `foo` would be located in `jquery.cytoscapeweb.layout.foo.js`.

## Defining an extension

Defining an extension is easy, and is best shown by example:

```js
$(function(){ // need to wait for jQuery.ready
  $.cytoscapeweb(type, function(){ // type could be "layout", "renderer", et cetera
    // implementation goes here
  });
});
```

The return type of the implementation function as well as any other behavioural expectations of the extension are described in the documentation for the specific extension types, linked to at the top of this document.