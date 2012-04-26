# Cytoscape Web documentation

## Index

* [API reference](wiki/Core) : Documentation on the Cytoscape Web core object
* [Walkthrough](wiki/Walkthrough) : Help for getting started using Cytoscape Web
* [FAQ](wiki/FrequentlyAskedQuestions) : Frequently asked questions
* [Examples](wiki/Examples) : Examples of code using Cytoscape Web that you will probably find useful
* [Architecture](wiki/Architecture) : A description architecture of Cytoscape Web and how you can extend Cytoscape Web with renderers, layouts, and so on
* [Google group](https://groups.google.com/d/forum/cytoscapeweb) : Ask questions, start discussions, and get the latest news

## About

Cytoscape Web is an open-source [graph](http://en.wikipedia.org/wiki/Graph_theory) visualisation library for the web.  It is written in JavaScript as a [jQuery](http://jquery.com) library.

Cytoscape Web allows you to easily display graphs in your websites.  Because Cytoscape Web allows the user to interact with the graph and the library allows the client to hook into user events, Cytoscape Web is easily integrated into your webapp, especially since Cytoscape Web supports both desktop browsers, like Chrome, and iOS browsers, like on the iPad.

Cytoscape Web also has graph analysis in mind:  The library contains a slew of useful functions in graph theory.

Cytoscape Web was developed at the [Donnelly Centre](http://tdccbr.med.utoronto.ca/) at the [University of Toronto](http://www.utoronto.ca/).

## Cytoscape Web and Cytoscape

Though Cytoscape Web shares its name with Cytoscape, Cytoscape Web is not Cytoscape.  Cytoscape Web is a JavaScript library for _programmers_.  It is not an app for end-users, nor can you just copy-paste some code to "automagically" make you a webapp.

Cytoscape Web is a jQuery UI plugin:  It gives you a reusable graph widget that you can integrate with the rest of your webapp with your own JS+jQuery code.  The keen members of the audience will point out that this means that Cytoscape plugins &mdash; written in Java &mdash; will obviously not work in Cytoscape Web &mdash; written in Java_Script_.

We do follow some similar philosophies with Cytoscape:  Graph style and data should be separate, and the library should provide core functionality with extensions and plugins adding more functionality on top.

## Contact

The main developers of Cytoscape Web are [Max Franz](http://maxfranz.com) and Christian Lopes.

If you want to ask a question about Cytoscape Web, please [ask it on Stack Overflow](http://stackoverflow.com/questions/ask?tags=cytoscapeweb), and tag your question with [`cytoscapeweb`](http://stackoverflow.com/questions/tagged/cytoscapeweb).

If you want to contact the developers of Cytoscape Web, please use the Google group, [cytoscapeweb](https://groups.google.com/forum/?fromgroups#!forum/cytoscapeweb).

## Licensing

Cytoscape Web is licensed under the LGPL.  You can find the [license](https://raw.github.com/Cytoweb/cytoscapeweb/master/LGPL-LICENSE.txt) in the [source repository](https://github.com/Cytoweb/cytoscapeweb).