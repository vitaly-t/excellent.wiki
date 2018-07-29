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

Every controlled element has property `controllers` - object with named controllers linked to the element.

```js
excellent.addController('myController', ctrl) {
    // ctrl = this

    this.onInit = function() {
        var ce = ctrl.find('*'); // finds all controlled DOM elements among children
        ce.forEach(function(e) {
            // we can access controllers by their name;

            // Suppose the element has e-bind="myController, otherController1, otherController2",
            // then we can access each controller like this:

            var c1 = e.controllers.myController; // this is us, i.e. c1 = ctrl
            var c2 = e.controllers.otherController1;
            var c3 = e.controllers.otherController2;

            c2.send('Hello 1'); // synchronously sending a message to controller
            c3.post('Hello 2'); // asynchronously sending a message to controller
        });
    };
    
}
```