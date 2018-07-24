Controllers communicate with each other in the most simplistic and generic way.

Each controller object has two functions for sending data to other controllers:

* `send(data)` - **synchronously** sends data into the controller
* `post(data, [cb])` - sends data into the controller **asynchronously**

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

Typically, a controller finds the recipient controller it wants to send the data, and then sends it.

**Example**

```js
excellent.addController('myController', function(ctrl) {

    this.onInit = function() {
        // onInit: means all controllers have finished initialization,
        //         and are now ready to communicate with each other.

        var recipient = /* we find the recipient controller here */
        var response1, response2;
       
        response1 = recipient.send('Hello!');

        recipient.post('Good Day!', function(r) {
            response2 = r;
        });

    };

});
```

And this is also how you parameterize controllers: you find it, and send it the required data.
