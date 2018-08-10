Controller refers to a function that implements it, as it controls the DOM element bound to it.

## Lifespan

A controller's lifespan consists of four stages:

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
        STAGE-2: Initialization:
                 - explicitly-bound controllers are ready for communications
                 - can extend other controllers here                   
    */
    };

    this.onPostInit = function() {
    /*
        STAGE-3: Post-initialization:
                 - controllers created through extension are ready to communicate
    */
    };

    this.onDestroy = function() {
    /*
        STAGE-4: Destruction. Our element has been removed from the DOM,
                 time to release all associated resources, if needed.
    */
    };

});
```

See the API:

* [addController]
* [onInit]
* [onPostInit]
* [onDestroy]

[onInit]:https://vitaly-t.github.io/excellent/EController.html#.event:onInit
[onPostInit]:https://vitaly-t.github.io/excellent/EController.html#.event:onPostInit
[onDestroy]:https://vitaly-t.github.io/excellent/EController.html#.event:onDestroy
[addController]:https://vitaly-t.github.io/excellent/ERoot.html#addController
