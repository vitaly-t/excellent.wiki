### Finding elements and controllers.

Since this library is all about direct DOM usage, you have all your standard search methods:

* Methods on the document level, like `document.querySelectorAll(selectors)`, etc.
* Methods on the element level inside controllers, via `this.node` property.

This library adds 5 methods to simplify search for <i>controlled elements</i>, using standard `selectors`:

| Method        | Details |   
| :------------- |:-------------|
| `excellent.find(selectors)`  | Searches for controlled elements in the entire document. |
| `excellent.findControllers(ctrlName)`  | Searches for controllers in the document that match the specified controller name. |
| `ctrl.find(selectors)`  | Searches for controlled elements within children. |
| `ctrl.findOne(selectors)`  | Searches for exactly one controlled element within children. It throws an error, if multiple or no elements found.|

Each of the above methods can be used only after initialization. And every <i>controlled element</i> has property `controllers` - object with named controllers linked to the element.

```js
excellent.addController('myController', function(ctrl) {
    // ctrl = this

    this.onInit = function() {
        var ce = this.find('*'); // finds all controlled DOM elements among children
        ce.forEach(function(e) {

            // Suppose the element has e-bind="ctrl_1, ctrl_2",
            // then we can access each controller via its name:

            var c1 = e.controllers.ctrl_1;
            var c2 = e.controllers.ctrl_2;

            c1.send('Hello 1'); // synchronously sending a message to controller
            c2.post('Hello 2'); // asynchronously sending a message to controller

            // or we can invoke any custom method that we know exists:
            c1.myCustomMethod(/* parameters */);
        });
    };
    
});
```