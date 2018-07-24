Controllers communicate with each other in the most simplistic and generic way.

Each controller object has two functions for sending data to other controllers:

* `ctrl.send(data)` - **synchronously** sends data into the controller
* `ctrl.post(data, [cb])` - sends data into the controller **asynchronously**

A controller that wants to receive data is expected to implement `onReceive` handler:

```js
ctrl.onReceive = function(data, sender) {
    // data = the data that was sent
    // sender = controller object that sent the data
    
    // you can return a response here, if needed
}
```