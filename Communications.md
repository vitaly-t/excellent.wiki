Controllers communicate with each other in the most simplistic and generic way.

Each controller object has two functions for sending data to other controllers:

* `ctrl.send(data)` - **synchronously** sends data into the controller
* `ctrl.post(data, [cb])` - sends data into the controller **asynchronously**

A controller that wants to receive data is expected to implement `onReceive` handler:

```js
excellent.addController('myController', function() {
 
    this.onReceive = function(data, sender) {
        // data = the data that was sent
        // sender = controller object that sent it
    
        // you can return a response here, if needed
    };
});
```

So typically, a controller first finds the recipient controllers it wants to send the data, and then sends it.

**Example**

```js
excellent.addController('myController', function(ctrl) {

    // IMPORTANT: Controllers can communicate with each other only after initialization!
  
    this.onInit = function() {

        var recipient = /* we find the recipient controller here */
        var response1, response2;
       
        response1 = recipient.send('Hello!');

        recipient.post('Good Day!', function(r) {
            response2 = r;
        });

    };

});
```
