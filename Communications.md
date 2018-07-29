Controllers communicate with each other in the most simplistic and generic way.

Each controller object has two functions for sending data to other controllers:

* `send(data)` - **synchronously** sends data into the controller
* `post(data, [cb])` - sends data into the controller **asynchronously**

A controller that wants to receive data is expected to implement `onReceive` handler:

```js
excellent.addController('recipient', function() {
 
    this.onReceive = function(data, sender) {
        // data = the data that was sent
        // sender = controller object that sent it
    
        // you can return a response here, if needed
    };
});
```

Typically, a controller finds the recipient controller it wants to send the data, and then sends it.

**Example**

```js
excellent.addController('myController', function(ctrl) {

    this.onInit = function() {
        // onInit: means all controllers have finished initialization,
        //         and are now ready to communicate with each other.

        // Send data to every child controller of this controller
        // that has controller name "recipient":
        ctrl.findControllers('recipient').forEach(function(r) {
            var response = r.send('Good Day!'); // sending data synchronously
        });

        // See also:
        // 1) excellent.findControllers(ctrlName) - finds all controllers in the document
        // 2) post(data, [cb]) - sends data asynchronously
    };

});
```

And this is also how you parameterize controllers: you find it, and send it the required data.
