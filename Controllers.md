Controller refers to a function that implements it, as it controls the DOM element bound to it.

## Lifespan

A controller's lifespan consists of three stages:

```js
excellent.addController('myController', function(ctrl) {

    /*
       STAGE-1: Construction
       - you can modify the element, via this.node
       - you can use services, via excellent.services
       - you can set up all the event handlers that you need
    */

    this.onInit = function() {
    /*
        STAGE-2: Initialization. At this point all controllers have finished their
                 initialization, and ready to communicate with each other.
                    
        In short, at this point you have access to 100% of the API:
        run search methods, extend other controlers, bind to dynamic elements, etc.
    */
    };

    this.onDestroy = function() {
    /*
        STAGE-3: Our element has been removed from the DOM,
                 time to release all associated resources, if needed.
    */
    };

});
```

See the API:

* [addController]
* [onInit]
* [onDestroy]

[onInit]:https://vitaly-t.github.io/excellent/EController.html#.event:onInit
[onDestroy]:https://vitaly-t.github.io/excellent/EController.html#.event:onDestroy
[addController]:https://vitaly-t.github.io/excellent/EController.html#addController
