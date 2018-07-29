### This explains how your can locate any element in the DOM.

Since this library is all about direct DOM usage, you have all your standard search methods:

* Methods on the document level, like `document.querySelectorAll(selectors)`, etc.
* Methods on the element level inside controllers, via `this.node` property.

This library however adds some methods to simplify search for controlled elements only:

| Method        | Details |   
| :------------- |:-------------|
| `excellent.find(selectors)`  | Searches for controlled elements in the entire document. |
| `ctrl.find(selectors)`  | Like calling `ctrl.node.querySelectAll(selectors)`, but filtered down to controlled elements only. |
| `ctrl.findOne(selectors)`  | Same as `ctrl.find(selectors)`, but expects and returns exactly one element, or else throws an error. |

