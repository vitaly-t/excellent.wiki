### Finding elements and controllers.

Since this library is all about direct DOM usage, you have all your standard search methods:

* Methods on the document level, like `document.querySelectorAll(selectors)`, etc.
* Methods on the element level inside controllers, via `this.node` property.

This library adds 3 methods to simplify search for <i>controlled elements</i>, using standard `selectors`:

| Method        | Details |   
| :------------- |:-------------|
| `excellent.find(selectors)`  | Searches for controlled elements in the entire document. |
| `ctrl.find(selectors)`  | Searches for controlled elements within children. |
| `ctrl.findOne(selectors)`  | Searches for exactly one controlled element within children. It throws an error if multiple or no elements found.|

Every controlled element has property `controllers`, which is an array of controller objects linked to the element.