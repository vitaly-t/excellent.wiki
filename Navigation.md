### This explains how your can locate any element in the DOM.

Since this library is all about direct DOM usage, you have all your standard search methods:

* Methods on the document level, like `document.querySelectorAll(selectors)`, etc.
* Methods on the element level inside controllers, via `this.node` property.

The library adds some methods to simplify search for controlled elements only:

| Method        | Plunker      
| :------------- |:-------------
| `exellent.find(selectors)` | searches for controlled elements in the entire document
| `ctrl.find(selectors)` | which is the same as `ctrl.node.querySelectAll(selectors)`, with the result filtered to just controlled elements.
| `ctrl.findOne(selectors)` | the same as `find`, but looks for and returns just one element. And if more than one or no elements found, it will throw an error.


